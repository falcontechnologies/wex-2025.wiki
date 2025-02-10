# Design Document

## Purpose

This document outlines the requirements for a stand-alone Subscription Management Application (SMA) aimed at providing users with a system to manage and track their subscriptions. Subscriptions might include, for example media, utilities, software, memberships or other types of subscription. The primary goal is to help users monitor upcoming payments, cancel or renew subscriptions, and keep an eye on their financial commitments.

## Basic Features

The application will allow users to:
* Add, edit, and remove subscriptions.
* Set payment reminders and renewal alerts.
* Track subscription costs, payment history, and upcoming bills.
* Categorize subscriptions for better organization (e.g., entertainment, utilities, software).
* Visualize spending patterns via charts and reports.
* Provide notifications for subscription renewals and payment dates.

## Architecture

The application will follow a modular architecture with a separation of concerns between the user interface, application logic, and data storage. The system will be designed as a stand-alone application, with local storage for user data, and optional cloud syncing capabilities for backup and cross-device access.

* Front-end: A User Interface (UI). The minimum need is a command line interface, but a UI designed using modern web technologies (React.js, Vue.js, or a similar framework) is desireable.
* Back-end: Server-side logic for managing data.
* Database: Local storage for standalone mode, with options for cloud-based storage via Firebase or SQLite.
* Notification Service: Integration with an external notification service (e.g., Firebase Cloud Messaging or local notifications) for alerting users about renewals and payment dates.

## Features

### User Authentication

* Sign-Up/Login: Users can create an account using email/password or third-party authentication (Google, Facebook).
* Account Recovery: Password reset functionality for account recovery.

### Subscription Management

* Add Subscription
* Edit Subscription
* Delete Subscription
* View Subscriptions

In addition to these functions, viewing Payment History and Recurring Payments is desired.

### Notifications

* Renewal Reminders: Alert the user about an upcoming renewal or payment date
* Expiry Alerts: Notify the user when a subscription is about to expire or needs manual renewal.

### Financial Tracking

It is desired to have the ability to determine several things about all subscriptions

* Total Spending Overview: The user can see a summary of their total monthly or annual spending on subscriptions
* Category Breakdown: The Overview can be refined by using the Subscription Category to filter the Overview.
* Trends and Analytics: A chart of the subscription spending over time

### Subscription Categories & Tags

An undetermined need is Subscription Category. How will we handle the set of categories for a subscription? Is this a user-created list, a fixed list or a fixed list with user customization? What are our options here? How much will each choice cost and how much effort is needed?

* Custom Tags: A user can apply a custom tag to each subscriptions to help them organize their subscriptions. This should allow filtering in any list display. The user will need to have a way to see all the existing tags and to add/edit/delete tags from the system.

### User Interface

The user should be able to interact with the system through a set of functional areas. Based on the selected UI method, the user needs controls to 
* see a dashboard of all active subscriptions, upcoming payments and recent payment history
* see a list of all subscriptions with basic (summary) details like name, cost and next payment
* see a set of subscriptions based on search criteria and filters (type, custom tag etc.)
* see a graphical report of the spending trends. Line or bar charts by month will be part of the minimum viable product

## Non-functional Requirements

* Unit tests will be needed for each function
* A method for the user to deploy the application to their computer
* Records of subscriptions must be stored between uses of the application.