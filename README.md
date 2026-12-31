# 💈 AI-Powered Barber Shop Booking Assistant

An intelligent barber shop booking assistant built with **n8n, Telegram, Google Gemini, and Google Sheets**. The system uses AI agents to communicate with customers, provide service information, check appointment availability, and manage bookings automatically.

## 🚀 Project Overview

This project automates customer communication and appointment management for a barber shop through Telegram.

Customers can interact with the AI assistant in Arabic using natural language to ask about available services, prices, service durations, and book appointments.

## ✨ Features

- **AI Customer Support:** Understands and responds to customer messages in Arabic.
- **Service Information:** Retrieves available services, prices, and durations from Google Sheets.
- **Appointment Availability:** Checks existing appointments before suggesting available times.
- **Smart Booking:** Collects customer information and confirms booking details before registration.
- **Conflict Prevention:** Prevents overlapping appointments.
- **Automatic Data Storage:** Saves confirmed appointments directly to Google Sheets.
- **Conversation Memory:** Maintains the main conversation context using n8n Memory.

## 🧠 AI Agent Architecture

The workflow consists of two specialized AI agents managed by a central Manager Agent.

### 1. Manager Agent
- Receives customer messages from Telegram.
- Understands the customer's request.
- Directs requests to the appropriate AI agent.
- Generates the final response.

### 2. Info Agent
- Retrieves service information using Google Sheets.
- Provides service names, prices, and durations.
- Answers questions based on stored information.

### 3. Booking Agent
- Checks appointment availability.
- Reads existing appointments.
- Verifies booking details.
- Prevents scheduling conflicts.
- Registers confirmed appointments.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI language model |
| Telegram Bot API | Customer interaction |
| Google Sheets | Services and appointments database |
| AI Agents | Intelligent task management |
| n8n Memory | Conversation context |

## 🔄 Workflow

1. Customer sends a message through Telegram.
2. Telegram Trigger receives the message.
3. Manager Agent analyzes the request.
4. Info Agent or Booking Agent handles the task.
5. Google Sheets provides the required information or stores a new booking.
6. Manager Agent generates the response.
7. Telegram sends the response back to the customer.

## 📅 Booking Rules

- Working hours: 09:00 AM – 06:00 PM.
- Sunday: Closed.
- One barber is available.
- Appointments cannot overlap.
- Past appointments are not allowed.
- Customer name, service, date, time, and confirmation are required before booking.
- A booking is confirmed only after successful registration.

## 📊 Google Sheets Structure

The project uses two sheets:

**1. Services**

Stores service information, including names, prices, and durations.

**2. Appointments**

Stores booking information:

| Field | Description |
|---|---|
| date | Appointment date |
| time | Appointment time |
| name | Customer name |
| service | Requested service |
| status | Booking status |
| chat_id | Telegram chat identifier |

## ⚙️ Setup Instructions

1. Import the workflow JSON file into n8n.
2. Create a Telegram Bot using BotFather.
3. Configure Telegram credentials in n8n.
4. Configure Google Gemini API credentials.
5. Connect Google Sheets using a Google Service Account.
6. Create the required `Services` and `Appointments` sheets.
7. Configure the spreadsheet nodes.
8. Activate the workflow and test it through Telegram.

## 🎯 Project Goal

The goal of this project is to demonstrate how AI agents and workflow automation can be combined to build a practical business solution that reduces manual work, improves customer experience, and automates appointment management.

---

**Built with:** n8n | Google Gemini | Telegram | Google Sheets
