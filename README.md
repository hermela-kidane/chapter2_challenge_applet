# Chapter 2 Challenge: The Applet Archaeologist

## Project Name: Chapter2_Challenge_Applett

## Problem Description
This project simulates the deprecated Java Applet technology to create a simple text animation using core concepts of the Applet lifecycle, multi-threading, and drawing. The goal is to understand the historical context and architecture of embedded client-side Java code.

## Part 2: Critical Analysis (Answers)

### 1. Security (The Sandbox Model)
Two critical actions an applet was NOT allowed to do:
* Access the Client's Local File System: Prohibited from reading or writing files on the user's computer without explicit permissions.
* Connect to Third-Party Servers: Restricted to making network connections only back to the original host (server and port) from which it was downloaded.

### 2. Modern Replacement
Applets have been replaced by a combination of three standard web technologies:
1.  HTML5: Provides the structure and container (DOM).
2.  CSS3: Handles the presentation and modern animations.
3.  JavaScript (JS): Handles all client-side logic and dynamic interaction.

### 3. Legacy (Importance)
Understanding Applets is important because:
* Security Foundation: The Applet sandbox model established security principles used in modern browsers to isolate untrusted web content.
* OOP/Concurrency Practice: Developing applets forced mastery of key multi-threading and lifecycle concepts, which are vital for modern server-side Java.
