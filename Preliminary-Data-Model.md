# Introduction

This document is a preliminary data model for the Subscription Management application.

# Assumptions

SQLite is the proposed target for the application. The model is written as SQLite SQL code.

# Commentary

Identify the entities and confirm that they match the entities from the requirements.

Identify the fields or attributes of each entity and compare this with the requirements.

Identify assumptions you can see about the model and make comments about this.

The work product from this page will be a discussion of the entities, attributes of those entities and any assumptions that you see that do not match the requirements.

Some terms may be unfamiliar to you. Ask about anything you are unfamiliar with.

# Model

```
CREATE TABLE IF NOT EXISTS user (
  id            INT PRIMARY KEY,
  username      TEXT NOT NULL,
  password      TEXT NOT NULL,
  role          TEXT NOT NULL,
  created_at    TIMESTAMPTZ,
  last_login    TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS subscription (
  id                INT PRIMARY KEY,
  user_id           INT,
  name              TEXT,
  service_provider  TEXT,
  start_date        TIMESTAMPTZ NOT NULL,
  expiry_date       TIMESTAMPTZ,
  is_trial          BOOLEAN NOT NULL,
  is_recurring      BOOLEAN NOT NULL,
  payment_frequency TEXT NOT NULL,
  cost              INT,
  status            TEXT NOT NULL,
  subscription_type TEXT,
  created_at        TIMESTAMPTZ,
  
  FOREIGN KEY (user_id) REFERENCES user(id)
);

CREATE TABLE IF NOT EXISTS payment_method (
  id          INT PRIMARY KEY,
  name        TEXT,
  type        TEXT,
  user_id     INT,

  FOREIGN KEY (user_id) REFERENCES user(id)
);

CREATE TABLE IF NOT EXISTS transaction_history (
  id              INT PRIMARY KEY,
  subscription_id INT,
  payment_id      INT,
  amount_paid     INT NOT NULL,
  date_paid       TIMESTAMPTZ,

  FOREIGN KEY (subscription_id) REFERENCES subscription(id),
  FOREIGN KEY (payment_id) REFERENCES payment_method(id)
);```