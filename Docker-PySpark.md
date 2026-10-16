Criar Dockerfile

FROM python:3.12-bookworm

RUN apt-get update && \
    apt-get install -y openjdk-17-jdk-headless && \
    rm -rf /var/lib/apt/lists/*

ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH="${JAVA_HOME}/bin:${PATH}"

RUN pip install pyspark jupyter

CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root"]

Depois execute

docker build -t pyspark-jupyter .

docker run --rm -p 8888:8888 -v ${PWD}:/app -w /app pyspark-jupyter