# docker
bgo也可以通过docker的方式来玩，这样可以避免手动安装ffmpeg和配置的问题，请确保熟悉docker的基本操作和概念

bgo在的docker image中的配置文件为`/etc/bililive-go/config.yml`，录像输出文件在`/srv/bililive`（VOLUME），API监听`8080`端口

- 在不指定参数时会以读配置文件的方式启动

    `docker run -v ~/Movies:/srv/bililive -d -p 8080:8080 chigusa/bililive-go`

- 在指定参数后会忽略配置文件，以指定的参数去启动

    `docker run -v ~/Movies:/srv/bililive --rm chigusa/bililive-go -o /srv/bililive -i https://www.panda.tv/10300`