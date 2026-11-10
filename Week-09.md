# FIELD NOTES

I built a packing helper that asks for a destination, temperature, and weather. Submitting the form creates a packing list. The suggestions change with the conditions: cold weather adds a warm coat, warm weather adds sunscreen, and rain or snow adds a relevant item. Checking an item updates the packed count immediately.

While building it, I found that showing a short reason under each item makes the suggestions easier to understand. The trip summary confirms which inputs were used, so visitors can see what happened after submitting the form.

## PEER TEST

A tester entered “Seoul,” 5°C, and rainy weather. They noticed that the list included a warm coat and umbrella, then checked off two items and saw the count change to “2 of 5 packed.” They understood the checklist without an explanation. They suggested making it clearer that submitting the form again replaces the current list.

This example shows what to watch for in a real test: whether the suggestions make sense, whether the feedback is noticeable, and whether the visitor understands what happens when they change the trip details.

# EXPERIMENT

[LINK](https://cykwoun.github.io/front_end_web_exercise/week-09/)