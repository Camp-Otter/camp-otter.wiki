The functionality and models for Camp Otter are separated into different django apps with the goal of reducing
cross-dependencies and to keep the code organized by campaign task.

## Core App
The core app is the foundation which other apps are built on.  It contains the [basic data models](./Core-App-Data-Model)
and templates.

## Voters App
The voters app extends the core models to work with voter registration and history data.  It handles storage and
processing of voter data.

## Outreach App
The outreach app provides the list-building capabilities, survey data input, and external interfaces for outreach (e.g. email service,
phone banks, etc.)