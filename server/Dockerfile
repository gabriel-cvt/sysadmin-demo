FROM ubuntu:22.04

RUN apt update && apt install -y \
    openssh-server \
    fail2ban \
    iptables \
    rsyslog \
    iproute2 \
    nano \
    && mkdir /var/run/sshd

# cria usuário para teste
RUN useradd -m demo && echo "demo:demo123" | chpasswd

# Configura LogLevel do ssh para modo DEBUG
RUN sed -i 's/#LogLevel INFO/LogLevel DEBUG/' /etc/ssh/sshd_config

COPY jail.local /etc/fail2ban/jail.local

EXPOSE 22

CMD rsyslogd && \
    service ssh start && \
    service fail2ban start && \
    tail -f /var/log/auth.log