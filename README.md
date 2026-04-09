# Document Management System

A document digitization and management system designed to replace manual paper-based workflows with a centralized and efficient digital solution.

## Overview

This project was built to handle daily operational reports, allowing users to submit, store and search documents through a structured system.

It simulates a real-world environment where document tracking, organization and retrieval are critical.

## Architecture

### Client

* Web interface for report submission
* Desktop application (Electron)
* Internal network communication

### Server

* Node.js (Express API)
* SQLite database
* PDF generation and storage

### Storage

* Automatic file organization per user
* Structured document storage

## Features

### Report Submission

* User identification
* Input validation
* Structured data entry

### Data Persistence

* SQLite database storage
* Timestamped records

### PDF Generation

* Automatic report generation
* Structured and consistent format

### Document Organization

* Automatic folder creation
* Unique file naming
* Scalable structure

### Search System

* Search by multiple fields
* Real-time results
* Designed for future OCR integration

### Access Control

* Basic authentication system
* Role separation (user/admin)

## Technologies

* PHP
* JavaScript
* Node.js
* Express
* SQLite
* PDFKit
* Electron

## Project Status

* Functional prototype
* Designed based on real-world needs
* Scalable architecture

## Roadmap

* OCR integration
* Advanced full-text search
* Admin dashboard
* Improved authentication system

## Author

Fábio Lopes
