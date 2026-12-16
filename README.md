# Call Billing App

An Android app that helps a small business track work time and phone calls with its clients and turn them into billable hours.

> **Note:** This app is used in production by a real business. The source code is kept private. This repository showcases the project. Screenshots use sample data.

## Screenshots
<p>
  <img src="screenshots/clients.jpg" width="250" alt="Clients screen">
  <img src="screenshots/report.jpg" width="250" alt="Monthly report">
  <img src="screenshots/location-alert.jpg" width="250" alt="Location alert">
</p>

## The Problem
The business works with many clients, by phone and on site, and charges them for the time spent. Calculating how much each client owes is slow and tedious to do by hand.

## The Solution
The app tracks calls and on-site work for each client and produces billing reports that show how much time was spent and how much each client owes.

## Features
- **Client management** with each client's phone numbers and work location
- **On-site work timer** that knows when you are at a client's location
- **Automatic stop:** when you leave the client's location, the app sends a notification and stops the timer if you don't return
- **Call log import** from the office phone (PDF or Excel)
- **Monthly report** per client, with total time in hours and minutes, number of calls and work sessions
- **Date range and client filters** for reports
- **Manual work entries** for work that wasn't tracked automatically
- **Export to Excel**
- **Local database:** all data is stored on the device

## My Role
I built the app end to end as an independent project:
- Gathered requirements from the business owner and planned the features and workflow before development
- Developed the app and delivered it for daily use
- Work with the client on an ongoing basis: prioritize feedback and change requests and deliver regular updates
- Currently developing an iOS version with the same functionality

## Technologies
- Kotlin
- Android (Android Studio)
- Location services and notifications
- Local database
- iOS version in progress (Xcode)

## Status
In daily use by a business, actively maintained, iOS version in development.
