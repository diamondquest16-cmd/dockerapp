
FROM eclipse-temurin:21-jdk

WORKDIR /app

COPY Hello.java .

RUN javac --add-modules jdk.httpserver Hello.java

EXPOSE 8080

CMD ["java", "--add-modules", "jdk.httpserver", "Hello"]
