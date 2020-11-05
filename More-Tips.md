# 更多姿势
除了上述一个一个输入参数，bgo也支持从配置文件读取参数，也更滋瓷这种使用方式，下面是一个🌰，直接通过`-c`参数指定配置文件路径，在配置文件中添加直播间

`bililive-go -c ./config.yml`

```yaml
# config.yml
rpc: 
  enable: false           # 是否开启API
  port: 127.0.0.1:8080    # 监听地址
  token: ""               # token
  tls:                    # tls配置
    enable: false
    cert_file: ""
    key_file: ""
debug: false              # debug模式
interval: 15              # 直播间状态查询间隔时间（秒）
out_put_path: ./          # 输出文件路径
live_rooms:               # 直播间url
    - https://www.panda.tv/10300
    - https://live.bilibili.com/1010
video_split_strategies:   # 分隔策略
    on_room_name_changed: false    # 是否在直播间名改变时分隔录像
    max_duration: 1h               # 单个录像最大时长

```

当然，上述配置文件的所有参数你也可以通过手工的方式来指定，CLI参数如下

```
      --help                 显示帮助信息
      --version              显示版本信息
      --debug                使用debug级log输出
  -t, --interval=20          直播见间状态查询间隔，默认20秒
  -o, --output="./"          录像输出文件路径
  -i, --input=INPUT ...      直播间地址，可以指定多个
  -c, --config=CONFIG        指定配置文件的路径
      --enable-rpc           开启 Http Rest API
      --rpc-addr=":8080"     Http Rest API 监听地址
      --rpc-token=RPC-TOKEN  Http Rest API 访问验证token
      --enable-rpc-tls       使用 TLS 保护Http Rest API
      --rpc-tls-cert-file=RPC-TLS-CERT-FILE
                             TLS 证书路径
      --rpc-tls-key-file=RPC-TLS-KEY-FILE
                             TLS 私钥路径
      --split-strategies    分隔策略
```