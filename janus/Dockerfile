FROM ubuntu

RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y janus && \
    rm -rf /var/lib/apt/lists

EXPOSE 8088/tcp

ENTRYPOINT ["/usr/bin/janus"]
