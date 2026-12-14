CloudBank Analytics

Project Overview
CloudBank Analytics is a cloud-hosted banking data analytics and reporting system developed using Python, Flask and AWS services.

The application provides basic banking operations and analytics through a web-based interface.

Technologies Used

* Python
* Flask
* HTML, CSS and JavaScript
* Amazon EC2
* Amazon DynamoDB
* AWS IAM
* Amazon SNS
* Gunicorn
* Nginx

Main Features

* User registration and login
* Customer dashboard
* Deposit and withdrawal
* Money transfer between users
* Transaction history
* Banking analytics and reports
* Suspicious transaction email alerts

AWS Services

* EC2: Hosts the Flask application.
* DynamoDB: Stores user and transaction data.
* IAM: Provides permissions for AWS service access.
* SNS: Sends transaction alert emails.

## Project Structure

* app.py – Main Flask application
* config.py – Application configuration
* requirements.txt – Python dependencies
* templates/ – HTML templates
* static/ – CSS, JavaScript and image files

Live Application
http://13.236.148.169

Installation

1. Install Python.
2. Install the required dependencies:

   pip install -r requirements.txt

3. Configure the required environment variables and AWS permissions.
4. Start the application using the appropriate Flask or Gunicorn configuration.

Disclaimer
This project is developed for educational and demonstration purposes only. It is not a production banking system. Do not use real banking credentials or real money.

