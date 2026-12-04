# Web Programming — Lab 3 | Telegram Bot

ITMO University · Variant 18765

[Base application](https://github.com/Not-N0w/web-lab3/tree/main)

## Additional Assignment

Extend the JSF application with a Java Telegram bot that supports:

- Submitting points through Telegram.
- Linking Telegram chats to browser sessions.
- Receiving real-time notifications via WebSocket.
- Synchronizing results between Telegram and the web application.

## Architecture

JSF managed beans handle the web interface. CDI services implement
the application logic and database operations. WebSocket endpoints
provide real-time communication between the browser and the bot.

![Architecture](img/architecture.png)

## Bot Interaction

The bot uses long polling and maintains a separate state for each
chat. State handlers process user input and route actions according
to the current interaction step.

![Bot State Management](img/bot-states.png)

## Session Synchronization

Each browser session and Telegram chat receives a unique UUID.
Users can link their sessions by entering the browser UUID in Telegram.

After synchronization, both clients share the same result history.
Points submitted through Telegram appear in the browser, while browser
submissions trigger Telegram notifications.

![Telegram Bot](img/telegram.jpg)

## Technologies

Java, JSF, PrimeFaces, CDI, JPA, Hibernate, PostgreSQL,
WildFly, WebSocket, Telegram Bot API.
