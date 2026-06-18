# Notification System Design

## Objective

Fetch notifications from the Notifications API and prioritize them for users.

## Priority Rules

1. Placement Notifications - Highest Priority
2. Result Notifications - Medium Priority
3. Event Notifications - Lowest Priority

## Sorting Logic

* First sort by notification category priority.
* Then sort by timestamp (newest first).
* Display top 10 notifications.

## Components

* Notification Fetch Service
* Priority Calculation Module
* Notification Display Component

## Workflow

1. Fetch notifications from API.
2. Assign priority scores.
3. Sort notifications.
4. Display top 10 prioritized notifications.
