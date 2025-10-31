# Tomorrow's Letter

*A minimalist web application to send letters to your future self. Write a message today, and have it delivered to your inbox at the exact date and time you choose in the future.*

## Overview

"Tomorrow's Letter" is a fire-and-forget application built to explore asynchronous task scheduling and background job processing. It provides a simple interface for a user to write a message, specify a recipient email, and choose a future delivery date.

The core of this project is a robust backend system that leverages Django, Celery, and RabbitMQ to ensure that each letter is reliably delivered at its scheduled time, whether it's tomorrow or ten years from now.

This project serves as a practical, hands-on example of building scalable, asynchronous systems in a Python environment.

## Tech Stack

-   **Backend Framework:** Django & Django REST Framework
-   **Database:** PostgreSQL
-   **Asynchronous Task Queue:** Celery
-   **Message Broker:** RabbitMQ
-   **Periodic Task Scheduler:** Celery Beat with `django-celery-beat`
-   **Environment Variables:** `python-decouple`