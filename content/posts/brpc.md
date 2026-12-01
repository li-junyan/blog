---
title: "brpc服务搭建"
date: 2022-11-17
tags: ["搜索", "es"]
---

# 安装

gitlab：https://github.com/apache/brpc

# 使用

## proto定义

```bash
syntax="proto3"; // proto2要求变量前有require option等
option cc_generic_services = true; //必须
message req_t
{
    string in = 1;
};
message res_t
{
    string out = 1;
};
service test_grpc
{
    rpc test(req_t) returns (res_t);    
};
```
## 编译proto

生成xxx.grpc.pb.cc xxx.grpc.pb.h

> protoc --grpc_out=. --plugin=protoc-gen-grpc=`which grpc_cpp_plugin` xxx.proto

生成xxx.pb.cc xxx.pb.h

> protoc --cpp_out=. --proto_path=. xxx.proto
## 服务端代码

```c++
#include "brpc/server.h"
#include "xxx_http.pb.h"
class xxx_http_t : public HttpService
{
public:
    xxx_http_t(){}
    ~xxx_http_t(){}
    void test( ::google::protobuf::RpcController* cntl_base,
                            const ::req_t* request,
                            ::res_t* response,
                            ::google::protobuf::Closure* done)
   {
    brpc::ClosureGuard done_guard(done);
    brpc::Controller * cntl = static_cast<brpc::Controller *>(cntl_base);
    cntl->set_always_print_primitive_fields(true);//proto3协议不返回默认数据，设置该项，为了保证参数都能够返回
    do_something(request, response);
    cntl->http_response().AppendHeader("Accept-encoding", "deflate,gzip");
    cntl->set_response_compress_type(brpc::COMPRESS_TYPE_GZIP);
    return;
   }
};


int main()
{
    brpc::Server server;
    xxx_http_t service_impl;
    if (server.AddService(  &service_impl,
                            brpc::SERVER_DOESNT_OWN_SERVICE,
                            "/xxx/v1   => test,"
                            "/yyy/v1   => test,"
                            ) != 0)
    {
        throw;
    }

    brpc::ServerOptions options;
    options.num_threads = threadnum;
    options.max_concurrency = threadnum * 100;
    options.bthread_init_count = threadnum;
    options.has_builtin_services = false;   // close builtin service
    options.h2_settings.stream_window_size = 1024 * 1024 * 40;	// 默认流窗口大小40M
    options.h2_settings.connection_window_size = 1024 * 1024 * 40;	// 默认流窗口大小40M
    if (server.Start(port, &options) != 0)
    {
        throw;
    }
    server.Join();
    server.RemoveService(&service_impl);
    return (void*)0;
}
```
