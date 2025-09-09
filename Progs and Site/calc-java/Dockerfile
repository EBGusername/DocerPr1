FROM openjdk:alpine

LABEL version = "1.0.1"

WORKDIR /src

COPY . /src/

RUN javac calc.java

CMD ["java", "calc" ]