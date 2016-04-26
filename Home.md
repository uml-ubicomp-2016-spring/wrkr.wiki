# Description

wrkr is a collaborative effort between a user's smart phone, smart watch, and PC with Leap Motion connected with our website to help prevent a vast majority of onset wrist problems such as carpal tunnel or De Quervain tendinitis.  The goal of this application is to track when an office worker is at a keyboard, and after spending a set amount of time on their computer, be prompted to exercise their wrists.  Our website will provide the user specialized exercises to execute above his/her Leap Motion device with feedback as to how (s)he is doing.

# User Stories

 - I want an application on my smartwatch to detect if I need to exercise my wrists.
 - I want my mobile phone app to also track if I’ve been sitting around on my computer for long (and by default, probably need a wrist exercise), given that it is in my pocket and not on the desk.
 - I want a web-based application to suggest wrist exercises and log my progress.
 - I want the web-based application to watch me do my wrist exercises and feedback when they are done and if I am doing them correctly.

# Features and Requirements

 - We need an accelerometer-enabled smartwatch to detect wrist motion using some form of algorithm/machine learning (complexity: high)
 - We need Leap Motion integration to track how the user is performing an exercise/how much they are exercising their wrists (complexity: high)
 - We want to ensure the user has done the exercise and has also done it correctly.  We should be able to store this data in a user database so we can go back on the data, e.g. to see if the user didn’t complete an exercise and should do more on the next exercise (complexity: medium)
 - Synchronizing accounts between phone/website is easily done with Google account integration (complexity: low)
 - The smart phone should also do data tracking.  If the user is walking or driving, we can stop tracking on the smart watch for the moment,and resume the wrist tracking when the user is sitting (complexity: medium)
 - The smart phone app could prompt for the user’s usual work schedule so we can drill down on what time we should be actively checking for user activity data (complexity: low-medium)
 - The smart phone app could prompt for the user’s usual work schedule or use location to drill down on what time or at what location we should be actively checking for user activity data (complexity: low-medium)
 - The user can have a score (karma) for motivation on the web-side.  Providing higher ratings to users for doing all their exercises and doing them correctly could provide motivation to continue using it on a regular basis (complexity: low-medium)
