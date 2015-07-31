This is an outline of tasks that need to be completed for the Parcel Assessment Tool

**Important Upcoming Dates:** 
 
_August 24_: Classes start: (New student onboarding)  
_November_: 
  
--

#### Data acquisition
- Fill out the rest of the zoning table so that includes values for all zones found in Kansas City
 - _Only includes zones found in Wendell Philips at the moment_
- Obtain data from Jackson County
- Obtain data from Kansas City
- Obtain more data in general

#### Interface
- **Reorganize the building envelope so that:**
 - It has a comparison page for the user to compare their selected parcels and building plan on a single page.
 - It has a vertical accordian with a panel per story count showing the floor data. (see image below)
![I'm still getting used to this tablet](https://raw.githubusercontent.com/QuestofIranon/Parcel-Assessment-Tool/gh-pages/mockups/accordian.png)

- Make the panel push the map to the side instead of overlaying it so that the map and panel can be used at the same time (on larger screens)
- Make the panel cover the entire screen on smaller screens

- **Make the search bar actually do something:**
 - Search for an exact parcel by address
 - Search for parcels within a radius of the searched for parcel?
 - Search for surrounding parcels of the searched for parcel?

- **Lower Priority Interface goals:**
 - Remove the map toggle and use leaflet maps as the base again
 - Implement google streetview as a side feature with a (user) transparent transition
 - Add more features to streetview
 - reword the "add to folder" button _or_ better clarify what "folder" means in the panel

#### Formulas/Calculations
- Review the formulas and how they're implemented in javascript to makesure they are correct (some of the tested output seemed to be off, but it could be due to placeholder data)
- Obtain detailed formulas and review if they would be better to use

#### GIS
- Set up a geolocation system (for mobile users and the search bar)
- Research methods for calculating/estimating blight
- Color code map based on blight
- Create other color codes for the user to select?

#### Wiki and Documentation
- This page: 
 - Right now this page mostly focuses on what the developers need to work on. It should also include what the students and other contributers need to do. 
- The code could probably use more comments in some areas