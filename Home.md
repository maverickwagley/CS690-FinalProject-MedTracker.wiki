# Scenario

A Day in the Life of Olivia 

Morning 

Olivia takes a sip of water and reaches for her medication bottle. She pauses, trying to remember—"Did I take this pill already or not?" She hesitates, worried about doubling the dose or skipping it by accident. 

Late Morning 

While running errands, Olivia gets a text from her mom reminding her about a follow-up doctor’s appointment next week. “I should write this down somewhere,” she thinks. She often forgets when her check-ups are due. 

Lunch 

At lunch, Olivia chats with a friend who tracks their health stats daily. “I log my symptoms and mood to see patterns,” they say. Olivia likes the idea but doesn’t want to use a complicated app. “I just need something simple,” she thinks. 

Afternoon 

Later in the day, Olivia feels a headache coming on. She wonders if it’s related to the new medication she started last week. “If I had a way to track symptoms alongside my medications, I might notice patterns,” she realizes. 

Evening 

As Olivia winds down for bed, she feels frustrated with how scattered her health notes are. “If I had a simple tool to track my medications, log symptoms, and remind me of doctor’s appointments, I’d feel so much more in control,” she resolves. 


# Business Requirement
This software exists to assist in and simplify the tracking of personal medical events and routines through a text based interface. 


# Use Cases/Functional Requirements
1. UC1: Track Medications Taken
> * FR1.1: A user can view a list of medications with each one indicating if it has been taken.
> * FR1.2: A user can edit the list of medications to indicate if each has been taken.
2. UC2: Log Symptoms Experienced
> * FR2.1: Give a field to enter the time/date and a description of the symptom.
> * FR2.2: Display a list of historical entries that can be read.
3. UC3: Receive Reminders for Upcoming Appointments When the App is Opened and Closed
> * FR3.1: Receive a reminder of nearest upcoming appointment when app is opened.
> * FR3.2: Receive a reminder of nearest upcoming appointment when app is closed.
4. UC4: Manage Users, Medication, and Appointments
> * FR4.1: A user can manage the list of medications taken.
> * FR4.2: A user can manage the list of upcoming appointments.
> * FR4.3: A user can manage their username.
5. UC5: View Historical Entries of each category
> * FR5.1: A user can view a list of symptom logs
> * FR5.2: A user can view a list of medication-taken logs

# Nonfunctional Requirements
1. NFR1: Robustness - The program is capable of handling any user input without failure. 

# Constraints
1. The UI will be console based.
2. The program will use the latest version of dotnet.

# Prioritization
1. NFR1 - Handle Any Input:
This is my first priority because if a user continually runs into bugs, they simply will not use the app. The user shouldn't be able to accidently break the app.
2. UC3 - Manage Users, Medication, and Appointments:
This is my second priority because the user will not be able to fulfill the other UC without this.
3. UC1 - Track Medication Taken:
This is my third priority because it was listed first in the scenario's final statement.
4. UC2 - Log Symptoms:
This is my fourth priority because it was listed second in the scenario's final statement.
5. UC3 - Receive Reminders:
This is my fifth priority because it was listed last in the scenario's final statement.
6. UC5 - View Historical Entries:
This is my sixth priority because it does not stop the user from fulfilling the main use cases.

# Prototype
Layout of Application
<img width="770" height="695" alt="medtracker-prototype-fullview" src="https://github.com/user-attachments/assets/7d5a90fc-5943-47f7-86f4-baa67ef00677" />




