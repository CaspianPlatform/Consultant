# Consultant

Client application for taking tests, knowledge assessment, and self-paced learning.

## About the Project

**Consultant** is a user-facing system designed for organizing learning and knowledge assessment. The application allows users to take interactive tests, review mistakes, track statistics, and create their own question sets.

Available as a [Telegram Mini App](https://core.telegram.org/bots/webapps) with data synchronization via [Telegram CloudStorage](https://core.telegram.org/bots/webapps#cloudstorage).

## Table of Contents

- [Features](#features)
  - [Testing](#testing)
  - [Test Configuration](#test-configuration)
  - [Time Control](#time-control)
  - [Favorites](#favorites)
  - [Personal Tests](#personal-tests)
  - [Statistics](#statistics)
  - [Mistake Review](#mistake-review)
  - [Data Persistence](#data-persistence)
  - [Cloud Synchronization](#cloud-synchronization)
  - [Telegram Mini App](#telegram-mini-app)
  - [Database Integration](#database-integration)
- [Technology Stack](#technology-stack)
- [Documentation](#documentation)
- [License](#license)

## Features

### Testing
- Taking interactive tests
- Support for questions with single and multiple correct answers

### Test Configuration
- Selecting the number of questions
- Setting the test range
- Shuffling questions and answer options

### Time Control
- Timer for the entire test
- Timer for individual questions

### Favorites
- Saving questions for later review

### Personal Tests
- Creating custom tests
- Editing tests
- Importing tests
- Deleting tests

### Statistics
- Results analysis
- Progress tracking
- Test history

### Mistake Review
- Returning to questions
- Analyzing incorrect answers

### Data Persistence
- Local storage of settings, results, and user progress

### Cloud Synchronization
- Data synchronization via [Telegram CloudStorage](https://core.telegram.org/bots/webapps#cloudstorage)

### Telegram Mini App
- Running inside [Telegram](https://telegram.org/)
- Built on the [Telegram Mini Apps](https://core.telegram.org/bots/webapps) platform

### Database Integration
- Fetching educational materials and tests from [GitHub](https://github.com/)

## Technology Stack

| Component | Solution |
|---|---|
| Platform | [Telegram Mini App](https://core.telegram.org/bots/webapps) |
| Synchronization | [Telegram CloudStorage](https://core.telegram.org/bots/webapps#cloudstorage) |
| Data Storage | Local + Cloud |
| Content Source | [GitHub](https://github.com/) |

## Documentation

- [Telegram Mini Apps — Documentation](https://core.telegram.org/bots/webapps)
- [Telegram CloudStorage](https://core.telegram.org/bots/webapps#cloudstorage)
- [GitHub REST API](https://docs.github.com/en/rest)

## License

This project is licensed under the [MIT](LICENSE) License.
