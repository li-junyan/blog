---
title: "C++ libcurl 超时踩坑：从 DNS 同步解析到 Linux CPU 调度"
date: 2026-12-22
draft: false
tags:
  - C++
  - libcurl
  - HTTP
  - Linux
  - DNS
---

在 C++ 项目中，经常会使用 libcurl 发起 HTTP 请求。通常情况下，只需要简单设置几个参数，就能完成请求：

```cpp
curl_easy_setopt(curl, CURLOPT_URL, url);
curl_easy_setopt(curl, CURLOPT_TIMEOUT, 3L);
curl_easy_perform(curl);
```

看起来很简单：设置一个 3 秒的超时时间，如果请求超过 3 秒，就应该返回超时错误。

但在实际项目中，我遇到了几个比较有意思的问题：

- 设置了请求超时，为什么 DNS 解析耗时很长时，超时却没有生效？
- 设置了连接超时，为什么 DNS 解析仍然可能导致请求长时间阻塞？
- 明明所有超时参数都配置好了，为什么在 CPU 使用率很高时，请求仍然会超出预期时间？

经过一番排查，发现 libcurl 的超时机制涉及多个阶段，同时还受到 DNS 解析方式以及 Linux 进程调度策略的影响。

这里记录一下几个踩坑点。

## 一、超时不是简单设置 CURLOPT_TIMEOUT 就够了

libcurl 提供了几个常见的超时配置。

### 1. CURLOPT_TIMEOUT

设置整个请求允许消耗的最大时间，单位为秒。

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT, 3L);
```

它控制的是整个传输过程的超时时间，而不是单纯的 HTTP 响应等待时间。

例如，一个请求可能经历以下几个阶段：

1. DNS 解析
2. TCP 连接
3. TLS 握手（HTTPS）
4. 发送 HTTP 请求
5. 等待服务端响应
6. 接收响应数据

这些阶段都会消耗请求时间。

### 2. CURLOPT_CONNECTTIMEOUT

设置建立连接阶段允许消耗的最大时间，单位为秒。

```cpp
curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT, 1L);
```

它主要约束连接建立过程，包括 DNS 解析以及后续的 TCP 连接、TLS 握手等连接阶段操作。

需要注意的是，`CURLOPT_TIMEOUT` 和 `CURLOPT_CONNECTTIMEOUT` 并不是两个可以简单相加的独立时间预算。

例如：

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT, 3L);
curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT, 1L);
```

整个请求最多允许消耗 3 秒，而连接阶段最多允许消耗 1 秒。

**这里有一个容易忽略的问题：DNS 解析。**

在实际使用中，如果 DNS 解析本身耗时较长，那么即使设置了连接超时，也不一定能够按照预期及时返回。

原因在于 DNS 解析器的实现方式，以及 DNS 操作是否能够被 libcurl 的超时机制有效管理。

## 二、DNS 解析可能成为超时控制的盲区

这是我遇到的第一个比较典型的问题。

假设我们设置：

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT, 3L);
curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT, 1L);
```

按照直觉，如果 DNS 解析耗时超过 1 秒，应该立即返回连接超时。

但实际情况并不总是如此。

libcurl 在某些构建配置下可能使用同步 DNS 解析方式。在这种情况下，DNS 解析可能通过系统解析接口完成，例如 `getaddrinfo()`。

问题在于：

**同步 DNS 解析并不一定能够被 libcurl 的常规超时机制及时中断。**

也就是说，即使 libcurl 已经配置了连接超时，底层 DNS 解析如果长时间阻塞，整个调用仍然可能无法按照预期及时返回。

举个例子：

| 请求阶段 | 耗时 |
| --- | ---: |
| DNS 解析 | 5 秒 |
| TCP 连接 | 10 ms |
| HTTP 响应 | 20 ms |

我们期望整个请求在 3 秒内结束，但实际可能要等 DNS 解析结束之后才能继续执行。

最终表现就是：配置了 3 秒超时，实际却耗时 5 秒甚至更长。

这里需要特别说明：DNS 解析没有一个统一固定的 1 秒默认超时。实际耗时会受到 `/etc/resolv.conf`、DNS 服务器响应、解析器重试策略等因素影响。

因此，在排查 libcurl 超时问题时，不能只看 `CURLOPT_TIMEOUT` 和 `CURLOPT_CONNECTTIMEOUT`，还需要关注 DNS 解析的实现方式。

## 三、异步 DNS：解决 DNS 阻塞问题

针对上面的问题，一个重要的解决方案就是使用异步 DNS 解析。

libcurl 支持通过 c-ares 或线程解析器实现异步 DNS。

### 1. 使用 c-ares

c-ares 是一个异步 DNS 解析库，可以让 DNS 查询以异步方式进行，不需要像传统同步解析那样一直阻塞在 `getaddrinfo()` 上。

如果 libcurl 编译时启用了 c-ares，就可以使用对应的异步 DNS 能力。

### 2. 使用线程解析器

如果没有使用 c-ares，也可以考虑使用 libcurl 的线程解析器。

它通过工作线程执行 DNS 解析，避免调用请求的线程直接阻塞在同步 DNS 操作中。

不过需要注意，线程解析器和 c-ares 的实现机制并不一样，具体支持情况取决于 libcurl 的构建配置。

### 3. 如何确认是否启用了异步 DNS？

可以通过以下命令查看 libcurl 的编译信息：

```bash
curl -V
```

重点关注输出中的 Features，以及是否包含 `AsynchDNS`。

也可以通过 libcurl 提供的接口检查：

```cpp
curl_version_info_data* info =
    curl_version_info(CURLVERSION_NOW);

if (info->features & CURL_VERSION_ASYNCHDNS) {
    printf("Async DNS is enabled\n");
} else {
    printf("Async DNS is disabled\n");
}
```

这里需要注意：

启用了 `AsynchDNS` 并不意味着 DNS 解析就绝对不会超时，也不意味着所有网络操作都可以被强制中断。

它主要解决的是同步 DNS 解析阻塞的问题。

在实际项目中，建议确认 libcurl 的编译配置，并结合 DNS 超时、重试策略以及请求整体超时进行测试。

## 四、超时参数都配置好了，CPU 占满时为什么还是不准？

这是另一个比较容易被忽略的问题。

假设我们已经做了前面的优化：

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT_MS, 3000L);
curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT_MS, 1000L);
```

同时也启用了异步 DNS。

按理说，请求应该能够在预期时间内返回。

但是在某些生产环境中，仍然会遇到请求实际耗时远超预期的情况。

进一步排查发现，当机器 CPU 使用率非常高时，这种现象尤其明显。

这里就涉及 Linux 的进程调度机制。

### 1. 超时依赖线程获得 CPU 执行机会

超时机制并不是一个独立于操作系统运行的魔法。

libcurl 需要依赖当前线程获得 CPU 执行机会，才能继续推进状态机、检查超时时间以及处理网络事件。

当 CPU 比较空闲时，线程通常能够及时获得调度。

但当 CPU 严重过载时，线程可能长时间处于 runnable 状态，却迟迟得不到 CPU。

这就会导致一个现象：

**超时的理论时间已经到了，但执行超时检查的线程还没有获得 CPU。**

因此，用户实际观察到的耗时可能明显超过配置的超时时间。

### 2. sched_latency_ns 和 sched_min_granularity_ns

Linux CFS 调度器有一些与调度延迟、调度粒度相关的参数，例如：

- `sched_latency_ns`
- `sched_min_granularity_ns`

可以通过以下命令查看：

```bash
sysctl kernel.sched_latency_ns
sysctl kernel.sched_min_granularity_ns
```

其中：

- `sched_latency_ns`：与调度周期、任务获得 CPU 时间的目标延迟有关。
- `sched_min_granularity_ns`：与单个任务最小调度时间片粒度有关。

在 CPU 竞争严重时，这些参数会影响任务获得 CPU 的时机，进而影响线程执行超时检查的实际时间。

需要注意，这些参数的具体作用与内核版本及调度器实现有关。较新的 Linux 内核还可能使用 EEVDF 等调度机制，因此不能简单认为修改这两个参数就一定能解决超时问题。

### 3. 如何排查？

可以从以下几个方面入手。

查看 CPU 使用率：

```bash
top
```

查看线程调度状态：

```bash
pidstat -wt 1
```

查看系统调度延迟：

```bash
perf sched record -- sleep 10
perf sched latency
```

重点关注线程是否长时间处于可运行状态，却没有获得 CPU。

如果确实存在严重的 CPU 调度延迟，那么仅仅调整 libcurl 的超时参数是无法从根本上解决问题的。

还需要结合业务负载、线程优先级、CPU 资源隔离以及容器 CPU 配额等因素进行排查。

## 五、一套相对完整的 libcurl 超时配置

综合上面的几个问题，在实际项目中，建议至少关注以下几个方面。

### 1. 设置整体超时和连接超时

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT_MS, 3000L);
curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT_MS, 1000L);
```

这里使用毫秒级接口，可以获得更灵活的时间配置。

### 2. 确认启用了异步 DNS

```cpp
curl_version_info_data* info =
    curl_version_info(CURLVERSION_NOW);

if (!(info->features & CURL_VERSION_ASYNCHDNS)) {
    // 根据业务要求决定是否告警或拒绝启动
}
```

### 3. 关注 CPU 调度延迟

如果业务对请求耗时有严格要求，除了网络层的超时配置，还需要关注：

- CPU 是否存在严重竞争。
- 线程是否长时间无法获得调度。
- 容器 CPU quota 是否限制了可用 CPU 时间。
- Linux 调度策略是否满足业务要求。

### 4. 记录各个阶段的耗时

建议在业务代码中记录请求的整体耗时，并利用 libcurl 的信息接口获取 DNS、连接、TLS、首字节等阶段耗时。

例如：

```cpp
double namelookup_time = 0;
double connect_time = 0;
double starttransfer_time = 0;
double total_time = 0;

curl_easy_getinfo(
    curl, CURLINFO_NAMELOOKUP_TIME, &namelookup_time);

curl_easy_getinfo(
    curl, CURLINFO_CONNECT_TIME, &connect_time);

curl_easy_getinfo(
    curl, CURLINFO_STARTTRANSFER_TIME, &starttransfer_time);

curl_easy_getinfo(
    curl, CURLINFO_TOTAL_TIME, &total_time);
```

通过这些数据，可以更容易定位请求到底慢在 DNS、连接建立，还是服务端响应阶段。

需要注意，这些指标是 libcurl 对请求阶段的累计耗时统计，不等同于线程实际获得 CPU 的时间。

## 六、总结

HTTP 请求的超时控制其实涉及多个层面：

1. **libcurl 层面**：整体超时、连接超时等参数是否配置合理。
2. **DNS 层面**：是否使用异步 DNS，避免同步解析阻塞。
3. **操作系统层面**：CPU 竞争和线程调度延迟是否影响超时检查。

因此，遇到线上 HTTP 请求超时不准确的问题时，不要只盯着 `CURLOPT_TIMEOUT`。

有时候问题并不在 HTTP，也不在 libcurl，而是在 DNS 解析方式，甚至是操作系统的调度机制。

**超时参数设置的是时间边界，而真正能否及时返回，还取决于整个调用链上的每一个环节。**
