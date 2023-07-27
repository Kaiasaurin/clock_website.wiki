# Clock Website Features

This repository contains the code for a clock website that displays the current time in various time zones. Here are the main features of the code:

## Time Display

The website displays the current time in various time zones. The time is displayed in the format of hours, minutes, and seconds. The time updates every second to ensure accuracy.

## Time Zone Support

The website supports multiple time zones. Each time zone has its own section on the website, and the current time in that time zone is displayed. The time zones are represented in the GMT format, for example, GMT+1, GMT+2, etc.

## Dynamic Time Update

The time displayed on the website is dynamic. It updates every second to reflect the current time accurately. This is achieved using JavaScript's `setInterval` function, which calls a function to update the time every 1000 milliseconds (1 second).

Remember, this code has a known issue with displaying GMT+ times and being 1 second ahead of the current time, which is documented in the "Timezone Display Issue and Solution" page of this wiki. 