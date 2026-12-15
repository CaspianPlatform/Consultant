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


# xAdmin

A separate system for managing educational content and the databases of the Consultant platform.

### Features

- **Educational Structure:** creating and managing universities, faculties, courses, and disciplines.
- **Test Management:** creating, editing, deleting, and organizing test materials.
- **Question Editor:** visual editing of questions and answer options.
- **RAW Editor:** direct work with source JSON data.
- **Data Import:** loading questions and tests from TXT files.
- **Preview:** checking the appearance and content of tests.
- **Search:** searching for tests and educational materials.
- **Diagnostics:** checking structure, data integrity, and detecting duplicates.
- **Analytics:** viewing statistics and exporting data to JSON and CSV.
- **Repository Management:** creating and managing GitHub repositories and files.
- **Multi-Repository Storage:** distributing educational data across multiple repositories.
- **Sharding:** splitting large databases into separate parts.
- **Change Control:** handling conflicts during data updates and verifying file integrity.


# Component Interaction

Consultant and xAdmin perform different tasks but operate on a shared educational data structure.

- **xAdmin** is responsible for creating, editing, organizing, and publishing test content.
- **Consultant** uses the published educational databases to provide users with access to testing.

Thus, the project combines a full-featured user learning platform with a separate system for administering educational content.



## License

This project is licensed under the [MIT](LICENSE) License.
