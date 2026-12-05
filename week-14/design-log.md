# Design Log: Week 14
**Student:** Dini Hassan
**Group:** 3
**Date:** 12/4/26

**Last week's feedback:** N/A - Grades not posted
**Where I used it:** N/A - Grades not posted

---

## Part 1: The Problem

> Tonight wasn't "save the shop to a file." Say what the problem actually was.

Tonight, we were tasked with defining how key shop components were saved across different runtimes and maintaining consistency between runs of the system.

---

## Part 2: What We Ended With

> Describe what happens in your group's final version when the application opens and there's a saved file: every class from `start` to the menu on the counter's window, which method each one runs, and in what order. Say where each ingredient object is built.

In our current version of the program, if there is an existing save file, the contents of it are written over the existing list of Ingredients and MenuItems. Either list will iterate over the existing version to ensure that there are no duplicates once the list is populated with save data.

---

## Part 3: One Decision That Moved or Held

> Think about the fix you wrote alone for the case, before the lecture: what it did, why it looked right then, and what tonight did to it.

Before working in this domain, I had believed the solution presented in the sketch to be nearly complete, only needing a few tweaks to complete the tests and functionality. However, once we had gone over the concept of serialization through a facade, I understood that we would need to build something more comprehensive to ensure that the data that exists in the program from a current run could be saved and loaded without a corruption or duplication of data.

---

## Part 4: Argue the Other Side

> Make the case that your group should have made its model classes `Serializable` and saved the facade with one `writeObject`, the way the textbook saves its library in 6.6.1. Then say what would have to be true about the application for that case to win.

If we had wanted to go with Serializable using a writeObject method, we would have had to standardize the type of data and have multiple classes to handle each different type of data that would need to be saved by the program. This would have, overall, required a duplication in code logic while also being less efficient.

---

## Part 5: What Could Break

> Think about the change to your model's classes most likely to happen before the final submission. Say which classes it touches, whether a file saved tonight would still load afterward, and what in your design decides that.

As a group, we're quite confident in the build we've produced, but there is still a degree of uncertainty with how much information we're saving. There were some talks mentioning that we would need to be saving the Inventory, and there was some level of discussion around how we could save the Inventory while also saving the Ingredients without there being any overlap. This is probably the largest issue we have to reconcile before completing a final check on our project.
