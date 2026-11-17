# FIELD NOTES — Week 10: Packing Helper (Weather API)

I continued working on my Packing Helper website from last week, but this time I wanted to use real weather data instead of having users enter the temperature manually.

I used the Open-Meteo API with fetch() to get the current temperature and weather conditions based on the destination.

At first, I had some trouble figuring out how to connect the city name to the weather data. I realized I needed to find the city's coordinates before requesting the weather.

I also experimented with loading and error messages. One thing I noticed was that without a loading message, it was hard to tell whether the website was actually doing anything.

What worked well was turning the API data into something useful. Instead of just displaying the weather, the website suggests what to pack based on the temperature and conditions.

I kept the design simple because I wanted the interaction to feel straightforward. I also kept the checklist feature from last week.

This exercise helped me understand how external data can change the behavior of a website and make a simple interaction more useful.

[EXPERIMENT](https://cykwoun.github.io/front_end_web_exercise/week-10/)

# FINAL PROJECT SEEDS

Final Project Ideas

Idea 1: Michel Majerus Interactive Website

For my final project, I would like to continue developing my Michel Majerus website from the midterm. I want to make the homepage more interactive by allowing users to customize and move the navigation bubbles around freely. Instead of having a fixed layout, visitors would have some control over how the website looks and feels. I also want to redesign parts of the interface to make the overall experience more intuitive and visually interesting. My goal is to create a website that feels more like an interactive playground rather than a traditional artist archive.

Idea 2: Interactive Personal Portfolio

Another idea is to create an interactive portfolio website to showcase my design and creative projects. Rather than using a traditional grid layout, I want to experiment with different ways of navigating and exploring my work. Visitors could interact with elements on the screen to discover projects, images, and information. I would like the website to reflect my personal visual style while still being easy to navigate.