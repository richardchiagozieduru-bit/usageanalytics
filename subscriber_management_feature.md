# Subscriber Management Feature

This document outlines the implementation plan for the new subscriber management feature.

## Feature Requirements

-   **Role-Based Access:** Managers can only view and manage subscribers assigned to them. Admins have full access to all subscribers.
-   **Subscriber Assignment:** Managers can claim existing, unassigned subscribers from a central list.
-   **Contact Management:** Managers can edit the contact information for the subscribers they manage.
-   **Admin Oversight:** Admins can reassign subscribers between different managers or mark them as unassigned.
-   **Dynamic Dashboards:** Dashboards will update in real-time to reflect a manager's current list of subscribers.

## Implementation Tasks

1.  **Define User Roles and Permissions:** Create a "Manager" group in Django's auth system and assign it the necessary permissions to view, and change `Subscriber` objects.
2.  **Create New Subscriber Model:** Implement a new `Subscriber` model. It will include fields for contact information (e.g., name, email, phone) and a `managed_by` foreign key to the `User` model (nullable, to represent unassigned subscribers).
3.  **Refactor Existing Models:** Identify all models currently using a simple `SubscriberName` field and refactor them to use a `ForeignKey` to the new `Subscriber` model. This will likely involve a data migration.
4.  **Manager Subscriber Selection UI:**
    -   Create a view that lists all subscribers where `managed_by` is `NULL`.
    -   Add a "Claim" button next to each subscriber.
    -   When a manager clicks "Claim," update the subscriber's `managed_by` field to the current manager's user ID.
5.  **Manager Edit Subscriber UI:**
    -   Create a form that allows managers to update the contact information fields of their assigned subscribers.
    -   The view should only allow editing of subscribers where `managed_by` matches the logged-in manager.
6.  **Admin Reassignment UI:**
    -   Create a view accessible only to admins.
    -   This view will list all subscribers and show who they are currently managed by.
    -   Provide a dropdown or similar UI to change the `managed_by` field to another user (who is in the "Manager" group) or set it to `NULL` (unassigned).
7.  **Role-Based Dashboard:**
    -   In the main dashboard view, check if the logged-in user is an admin or a manager.
    -   If the user is a manager, filter the subscriber list to show only those where `managed_by` matches their ID.
    -   If the user is an admin, show all subscribers.
8.  **Update Admin Interface:**
    -   Register the new `Subscriber` model in `admin.py`.
    -   Customize the `list_display` to show important fields like `name`, `email`, and `managed_by`.
    -   Add `managed_by` to the `list_filter` and `search_fields` for easier administration.