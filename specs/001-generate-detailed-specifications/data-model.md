# Data Model: Home Nursing Care Website

This document outlines the data structures for the key entities of the website.

## Service

Represents a nursing care option offered by the company.

- `name`: string (e.g., "Pressure Sore Treatment", "Physiotherapy")
- `description`: string
- `image`: string (URL or path to an image)

## Team Member

Represents a staff member of the company.

- `name`: string (e.g., "Junaid Amanat", "Theo")
- `role`: string (e.g., "CEO", "General Manager")
- `contact`: string (e.g., WhatsApp number)
- `photo`: string (URL or path to a photo)

## Testimonial

Represents feedback from a client.

- `client_name`: string
- `feedback_text`: string
- `rating`: number (e.g., 1-5)

## Contact Form Submission

Represents a submission from the contact form.

- `name`: string
- `email`: string
- `phone`: string
- `message`: string
