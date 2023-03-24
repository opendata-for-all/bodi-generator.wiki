# Run the bots

Once the chatbot is generated, you can compile & run it:
```bash
cd <bot-folder>
mvn clean compile
```

To run the chatbot tests:

```bash
mvn test
```

To run the chatbot itself:

```bash
mvn exec:java -Dexec.mainClass="com.xatkit.bot.App"
```