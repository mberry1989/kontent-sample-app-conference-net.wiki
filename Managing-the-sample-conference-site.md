# General

## Reusable content
[Linked Items](https://docs.kontent.ai/tutorials/assorted-items/dive-deeper-into-kentico-kontent/terminology#a-linked-item) and [Components](https://docs.kontent.ai/tutorials/assorted-items/dive-deeper-into-kentico-kontent/terminology#a-component) are used widely across the sample conference site in order to keep content consistent across agendas and conferences. Below are the commonly reused content types in the Konference project and their relationships:

* **Presentation**
  * A _Presentation_ item can be used in multiple _Agenda Items_, as the same presentation can be repeated multiple times at multiple different conferences.
* **Speaker**
  * A _Speaker_ item can be used in multiple _Agenda Items_, as a person can speak in multiple times at the same conference or at different conferences.
* **Sponsor**
  * _Sponsors_ can be used across multiple _Home _items, as the same company can sponsor multiple different conferences in different locations.
* **Room**
  * _Rooms_ can be used across multiple different _Agenda Items_, since throughout an event a room can be used for more than one presentation.
* **Ticket**
  * _Tickets_ can be used across multiple Registration items, since ticket prices and names may be the same at multiple different conferences.
* **Tweet**
  * _Tweets_ can be used across the site in [_Rich Text Elements_](https://docs.kontent.ai/tutorials/set-up-projects/define-content-models/content-type-elements-reference#a-content-elements) as components or linked items.
* **YouTube video**
  * _YouTube Videos_ can be used across the site in _Rich Text Elements_ as components or linked items.
* **Venue**
  * Venues can be used across different _Home_ pages, as a venue can be used for multiple different conferences.

## Non-reusable content

* **Home**
  * _Home_ items are specific to a single conference. A conference occurs at a specific date, venue, and location.
* **Agenda Blocks**
  * _Agenda Blocks_ are specific to a single conference. They contain the _Agendas_ correlated to different days, times, or venues used during the conference. 
* **Agendas**
  * _Agendas_ are specific to a single _Agenda Block_. They contain the _Agenda Items_ that occur during specific times and dates during the conference.
* **Agenda Item**
  * _Agenda Items_ are specific to a single _Agenda_. They occur at a specific time and location, and can vary in which _Room_ is being used, which _Speaker_ is presenting, and which _Presentation_ is used.

## [Taxonomy](https://docs.kontent.ai/tutorials/assorted-items/dive-deeper-into-kentico-kontent/terminology#a-taxonomy)
The "Konference" sample site is modeled around the concept of having a conference occur in multiple locations on different dates. To make this possible, a "Location" taxonomy group is used throughout the content types.

## Venue Map Source
The _Map Source_ element in a _Venue_ content item can be found by:
1. Visiting https://www.google.com/maps
2. Clicking "Share"
3. Clicking "Embed a map"
4. Copying the _src_ url of the iframe element. Example: 

> https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2920.1175014633877!2d-71.50716438429353!3d42.95472820533111!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x89e24bdee4a886d7%3A0x7a7f5aad94551a2b!2s15%20Constitution%20Dr%2C%20Bedford%2C%20NH%2003110!5e0!3m2!1sen!2sus!4v1584458501873!5m2!1sen!2sus

# Extras

## Hubspot/Registration
A simple HubSpot form can be used in the _Registration Form_ content type. This showcases how a company may use an external service to collect form data or handle event registrations. Please note that this is a basic example and should be expanded upon in a live project. To add a HubSpot form:

1. Create a form on https://app.hubspot.com/ (documentation can be found [here] (https://knowledge.hubspot.com/forms/create-forms))
2. Find your Form ID and Portal ID in HubSpot using the instructions [here](https://knowledge.hubspot.com/forms/find-your-form-guid)
3. Create a _Hubspot Form_ content item in Kentico Kontent and fill out the Form ID and Portal ID values from step 2

The Hubspot form can be added as a linked item to a _Registration_ content item in the "Form" element. 

## Tweets
Tweets can be added to Rich Text Elements using the guidance provided in the Kentico Kontent documentation [here].(https://docs.kontent.ai/tutorials/write-and-collaborate/structure-your-content/inserting-tweets-into-blog-posts)

An example of a Tweet can be found on the Petr Palas speaker biography here: https://konnections.herokuapp.com/Denver/Speakers/petr_palas

## YouTube videos
The _Video ID_ element in a _YouTube_ content item can be found by:
1. Visiting https://www.youtube.com/
2. Clicking "Share"
3. Copying the video's ID after the final slash in the url. Example: 

> https://youtu.be/q7LzVyqO8Es

The Video ID is _q7LzVyqO8Es_

An example of a YouTube recording can be found on an agenda item here: 
https://konnections.herokuapp.com/Denver/Agenda/the-true-power-of-headless-cms-is-in-its-marriage-with-iot

***
# Using the "Minimal" copy

Below are steps to create a minimal version of the Konference project demonstrating one conference held at a single location, with one agenda, one agenda item, and one speaker who is giving a single presentation.

### Steps
Create a(n)...

1. _Location_ taxonomy term
2. _Home_ content item
3. _Venue_ content item and add it to _Home_ from step 2
4. _Agenda Block_ item
5. _Agenda_ content item and add it to the _Agenda Block_ from step 4
6. _Agenda Item_ content item and add it to the _Agenda_ from step 5
7. _Speaker_ content item and add it to the _Agenda Item_ from step 6
8. _Presentation_ content item and add it to the _Agenda Item_ from step 6
9. Publish the content items
10. Follow the instructions in the [Connecting to your project manually](https://github.com/kentico-michaelb/kontent-sample-app-conference-net#connecting-to-your-project-manually) section of the ReadMe.