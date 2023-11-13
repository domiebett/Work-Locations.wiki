# Work Locations Documentation

Welcome to the official documentation for the [Your Project Name] project! This comprehensive guide is designed to provide you with everything you need to understand, install, configure, and use our project effectively.

## Overview

Work Locations is a user-friendly tool crafted to streamline the management of your various work locations and offices. Whether you're a digital nomad juggling remote workstations or a company managing multiple office spaces, Work Locations has you covered.

## Getting started.

### Installation Guide for Work Locations

#### Prerequisites

Before you begin, ensure that you have the following installed on your machine:

- [Node.js](https://nodejs.org/) (version 16.14.0 or higher)
- [npm](https://www.npmjs.com/) (version 8.19.4 or higher)
- [Angular CLI](https://angular.io/cli) (installed globally)

#### Clone the Repository

```bash
git clone https://github.com/domiebett/Work-Locations.git
cd Work-Locations
```

#### Install Dependencies
```bash
npm install
```

#### Serve the application Locally
```bash
ng serve
```

Navigate to `http://localhost:4200/` in your browser.

## Usage Guide

### User Interface Overview

#### Home page
![Screenshot 2023-11-14 at 00 46 46](https://github.com/domiebett/Work-Locations/assets/14890939/6e132cd6-7c99-434a-bb2c-9c500ac4a5fe)

#### Switching Views
This app has two provided views, a list view and a grid view. To switch between the two views, you can use the view toggle:

##### Switch to grid view
![switch to grid](https://github.com/domiebett/Work-Locations/assets/14890939/7b2491a2-42cd-4134-8bb5-40370ee85356)

##### Switch to list view
![switch to list](https://github.com/domiebett/Work-Locations/assets/14890939/f079b7b4-3b1a-408e-b367-ce52c3867ae4)

#### Navigating list view

The list view is a nested accordion style view with nested accordions displaying countries at the top most level, followed by cities and offices at the bottom most level.

![first list view click](https://github.com/domiebett/Work-Locations/assets/14890939/a01238d5-866d-4165-9913-e7720f052d9b)

![second list view click](https://github.com/domiebett/Work-Locations/assets/14890939/e262b051-87d4-4beb-a5dd-86191070522f)

![third list view click](https://github.com/domiebett/Work-Locations/assets/14890939/b0b0ffc8-b831-45c2-850f-3e47b3e5ee7d)

#### Navigating grid view

##### Opening locations
![first grid click](https://github.com/domiebett/Work-Locations/assets/14890939/286f63a1-66cc-412d-9449-c0bb927ddc82)
![second grid click](https://github.com/domiebett/Work-Locations/assets/14890939/b22cd4b1-6b55-4022-88da-9318cf66e4e2)

##### Using breadcrumbs to navigate

You can use the bread crumbs to navigate back to a specific location or to the root level.

![third grid click](https://github.com/domiebett/Work-Locations/assets/14890939/c2bb7981-2dab-4a84-a9ca-e6bbf2eef2f0)

#### Adding a new location

If you add a location without providing the parent location, it will get added to the top most level, as a country.

![first add](https://github.com/domiebett/Work-Locations/assets/14890939/f411d5f4-709f-491e-a1e3-57630b4c11d6)
![second add](https://github.com/domiebett/Work-Locations/assets/14890939/e33a2b73-b84d-46fc-b7ba-75b03704880b)
![third add](https://github.com/domiebett/Work-Locations/assets/14890939/92c9a8c1-5db6-4643-bfa5-1f5a8ec1554c)
![fourth add](https://github.com/domiebett/Work-Locations/assets/14890939/44534864-3c82-4853-ba13-cb024a62e62c)
