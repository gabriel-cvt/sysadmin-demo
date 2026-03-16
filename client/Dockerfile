FROM ubuntu:22.04

RUN apt update && apt install -y \
    openssh-client \
    hydra \
    iputils-ping \
    nano

COPY senhas.txt /senhas.txt

CMD ["bash"]