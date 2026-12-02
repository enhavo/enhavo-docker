FROM phusion/baseimage:resolute-1.0.27
CMD ["/sbin/my_init"]

ENV COREPACK_HOME=/usr/local/share/corepack \
    COREPACK_ENABLE_DOWNLOAD_PROMPT=0

RUN mkdir /etc/ssh/key && \
    rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* && \
    rm -rf /var/www/html && \
    rm -f /etc/service/sshd/down && \
    apt-get clean && \
    apt-get -y install curl dirmngr apt-transport-https lsb-release ca-certificates && \
    curl -sL https://deb.nodesource.com/setup_24.x | bash - && \
    apt-get -y update  && \
    apt-get -y upgrade  && \
    apt-get -y install nodejs && \
    apt-get -y install git && \
    apt-get -y install sudo && \
    apt-get -y install ffmpeg && \
    apt-get -y install optipng && \
    apt-get -y install jpegoptim && \
    apt-get -y install gifsicle && \
    apt-get -y install pngquant && \
    apt-get -y install supervisor && \
    apt-get -y install unzip && \
    apt-get -y install rsync && \
    corepack enable && \
    mkdir -p $COREPACK_HOME && \
    chmod -R a+rwX $COREPACK_HOME && \
    printf 'COREPACK_HOME=%s\nCOREPACK_ENABLE_DOWNLOAD_PROMPT=0\n' "$COREPACK_HOME" >> /etc/environment && \
    npm install -g svgo && \
    apt-get -y --allow-releaseinfo-change update

COPY /ssh/sshd_config /etc/ssh/sshd_config
COPY /my_init.d/00_regen_ssh_host_keys.sh /etc/my_init.d/00_regen_ssh_host_keys.sh
COPY /my_init.d/00_supervisor.sh /etc/my_init.d/00_supervisor.sh

RUN chmod 744 /etc/my_init.d/00_regen_ssh_host_keys.sh && \
    chmod 744 /etc/my_init.d/00_supervisor.sh

EXPOSE 22
