# Clock Website Features

This repository contains the code for a clock website that displays the current time in various time zones. Here are the main features of the code:

## Time Display

The website displays the current time in various time zones. The time is displayed in the format of hours, minutes, and seconds. The time updates every second to ensure accuracy.

## Time Zone Support

The website supports multiple time zones. Each time zone has its own section on the website, and the current time in that time zone is displayed. The time zones are represented in the GMT format, for example, GMT+1, GMT+2, etc.

## Dynamic Time Update

The time displayed on the website is dynamic. It updates every second to reflect the current time accurately. This is achieved using JavaScript's `setInterval` function, which calls a function to update the time every 1000 milliseconds (1 second).

## HTML and CSS

The website is built using HTML and CSS. HTML is used to structure the content of the website, and CSS is used to style the website. Each time zone has its own `div` element in the HTML, and these `div` elements are styled using CSS to create a clean and organized layout.

## JavaScript

JavaScript is used to handle the dynamic aspects of the website, such as fetching the current time and updating the time display. The JavaScript code interacts with the HTML elements to update the time displayed for each time zone.

Remember, this code has a known issue with displaying GMT+ times, which is documented in the "Timezone Display Issue and Solution" page of this wiki.