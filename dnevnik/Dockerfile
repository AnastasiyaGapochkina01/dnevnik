FROM ubuntu:22.04
RUN apt update && apt install -y \
    nano \
    python3 \
    python3-pip \
    python3-dev \
    default-libmysqlclient-dev \
    build-essential \
    pkg-config

WORKDIR /dnevnik
RUN export FLASK_APP=app
RUN export FLASK_ENV=development
COPY . .
RUN python3 -m pip install -r requirements.txt
ENTRYPOINT ["flask", "run", "--host=0.0.0.0"]
