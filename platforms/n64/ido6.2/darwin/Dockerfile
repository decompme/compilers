# NOTE: This file is generated automatically via template.py. Do not edit manually!


FROM alpine:3.18 AS base

RUN mkdir -p /compilers/n64/ido6.2

RUN wget -O ido-6.2-recomp-linux.tar.gz "https://github.com/decompals/ido-static-recomp/releases/download/v1.2/ido-6.2-recomp-linux.tar.gz"
RUN tar xvzf ido-6.2-recomp-linux.tar.gz -C /compilers/n64/ido6.2

RUN chown -R root:root /compilers/n64/ido6.2/
RUN chmod +x /compilers/n64/ido6.2/*


FROM scratch AS release

COPY --from=base /compilers /compilers
