Project Overview
This project demonstrates an AI‑driven test‑drive booking solution for an automotive OEM using Salesforce Automotive Cloud and Agentforce. It replaces long manual forms with a conversational experience that captures customer intent, automates record creation, routes bookings to the correct showroom, and sends instant confirmations via chat or WhatsApp.

 Business Objective

Reduce customer drop‑off caused by lengthy test‑drive forms
Improve test‑drive conversion rates
Eliminate manual follow‑ups and missing data
Provide a seamless, low‑friction booking experience


Solution Summary

Agentforce handles the conversational booking flow
Automotive Cloud stores Leads, Vehicles, Test Drives, Dealers, and Showrooms
Salesforce Flows manage routing and confirmations
Digital Engagement enables omni‑channel communication (Web Chat / WhatsApp)


 Data Model Used

Lead (Standard) – Represents the customer
TestDrive__c (Custom) – Represents a test‑drive booking
Vehicle (Standard) – Represents the vehicle model
Account (Standard) – Represents the dealer
Location (Standard) – Represents the physical showroom


Agentforce Configuration
 
Agent Name: Test Drive Agent

Developer Name :Test_Drive_Agent

Agent Responsibilities:

Capture vehicle model, preferred date/time, and ZIP code
Confirm booking details with the customer
Automatically create Lead and Test Drive records
Trigger downstream automation

 Salesforce custom Flows Used

Agentforce_Test_Drive_Automation - for saving the data into test drive object
GetVehicleModels- and to get the avialable vehicle models
🌐 Experience & Channels
Experience Site:

Tesr drive (Experience) 
Link:[https://orgfarm-164d37a2ff.my.site.com/ElectraT...](https://orgfarm-164d37a2ff.my.site.com/ElectraTestdrive/s/)

Digital Engagement Settings:

Messaging Channel: Test_Drive
Message Type:Embedded Messaging

Omni-Channel Routing:
Routing Type: Agentforce Service Agent
Agentforce Service Agent :Test Drive Agent
Fallback Queue: Messaging Queue

 End‑to‑End Flow

Customer interacts with Agentforce via Enhanced Chat
Agentforce captures required details conversationally
Lead and Test Drive records are created automatically
Flow routes booking to the nearest showroom
Customer receives instant booking confirmation


 Outcome
This solution delivers a seamless, AI‑first test‑drive booking journey that improves customer experience, ensures clean data capture, and reduces manual operational effort—fully aligned with Salesforce Automotive Cloud best practices.
