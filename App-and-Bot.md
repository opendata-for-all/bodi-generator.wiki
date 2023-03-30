[App](https://github.com/opendata-for-all/bodi-generator/blob/main/src/main/java/com/xatkit/bot/App.java) runs the bot application. It contains the following attributes:

- A dedicated [Bot](https://github.com/opendata-for-all/bodi-generator/blob/main/src/main/java/com/xatkit/bot/Bot.java) for each language.
- A [NLPServerClient](https://github.com/opendata-for-all/bodi-generator/blob/main/src/main/java/com/xatkit/bot/nlp/NLPServerClient.java) to make queries to the external server running NLP models.
- A [SqlEngine](https://github.com/opendata-for-all/bodi-generator/blob/main/src/main/java/com/xatkit/bot/sql/SqlEngine.java) in charge of communicating with the DB storing the datasets.

Each [Bot](https://github.com/opendata-for-all/bodi-generator/blob/main/src/main/java/com/xatkit/bot/Bot.java) is mainly composed by:

- A set of entities (e.g. "salary")
- A set of intents with entities as parameters (e.g. "give me the maximum salary")
- A set of states with transitions to other states (triggered by intents)
- A set of workflows: predefined tasks (sequences of states) the chatbot can execute when a specific user question is identified.

