FROM python:3.13-slim-trixie

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    COVERAGE_FILE=/tmp/.coverage \
    PYTHONPATH=/var/task:/var/task/alfred

RUN apt-get update \
 && apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*

COPY requirements/dev.txt requirements/test.txt /tmp/requirements/
RUN pip install --no-cache-dir --only-binary=:all: \
      -r /tmp/requirements/dev.txt \
      -r /tmp/requirements/test.txt

RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
WORKDIR /var/task
USER 10001:10001
