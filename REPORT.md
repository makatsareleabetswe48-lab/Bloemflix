# BloemmShelf Website Report

## Introduction

Our group made a website called BloemShelf. It is a sample website where people can look through films and documentaries. It is only a class project. People cannot watch full movies on our website or make a real account.

## What the website can do

The home page has a menu and a featured section. The Browse part shows 12 sample titles from different genres. Each title has a picture, name, genre, year, length and a short description.

A visitor can type in the search box to look for a title or words in its description. The genre menu can be used to show one type of film. Pressing Details opens a box with more information and a link to a sample trailer.

The My List buttons let a visitor save a title or remove it. The list uses localStorage, so the saved titles stay in the same browser after the page is refreshed. The sign-up form is only a demonstration. It checks the name and email but does not send or save the information.

## How we made it

We used HTML to make the different parts of the page, like the navigation, main sections, cards, form and footer. We used a separate CSS file to add the pink colours, spacing, borders and mobile styles.

We also used Bootstrap. It helped us make the navigation menu, buttons, form, grid, pop-up details box and message toast. The Bootstrap grid changes how many cards fit across the screen. Our CSS media query also makes the heading and pictures smaller on a phone.

The film information is written as JavaScript objects in an array. JavaScript loops through the array and makes the title cards. We used functions and events for the search, genre menu, details box, My List and form.

The website tries to get the catalogue from `titles.json` using Fetch. If Fetch does not work, the website shows the catalogue saved in the JavaScript file and displays a message. Fetch may not work if the page is opened by double-clicking the HTML file, so it should be run using a local server or website host.

## Images and trailer links

The catalogue uses sample landscape pictures from Unsplash. They are examples and are not official movie posters. Unsplash information is at https://unsplash.com/license.

The trailer buttons open YouTube search results for the selected film or anime title. We used search links because the exact official trailer links should be checked by the group before submission. The sample pictures are illustrative Unsplash photos, not official movie posters. An internet connection is needed for the pictures, Bootstrap and trailer links.

## Accessibility and screen sizes

We added text labels to the form, alternative text to the pictures, and focus outlines for links and buttons. The website uses a responsive Bootstrap menu and a media query so it can be used on smaller screens. We should check it on both a computer and a phone before submitting.


```text
python -m http.server 8000
```

Before submission, we should check the search, genre filter, details, trailer links, My List, form messages, pictures and page layout. We should keep the public website online and unchanged until marking is finished. We should submit the website URL and the ZIP file containing the code. If we use a code repository, we can include its link as extra information.

