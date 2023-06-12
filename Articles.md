# Writing clear conditionals

While crashing through setting up my server, I kept thinking about how badly I wanted it to work and that I would refactor later. While thinking about refactoring, I had in insight in how I should write my conditional statements in the future: make my conditionals visually imply their meaning. 

So what do I mean? How did this come up? 

While implementing two of my endpoints, `PUT /api/bookings/:bookingId` and `POST /api/spots/:spotId/bookings`, I needed to implement logic to account for whether the user’s submitted booking conflicts with an existing booking on a spot. To hack this together, I decided to create a series of conditionals to examine whether

1. The proposed booking’s start date begins within the existing booking
2. The proposed booking’s end date begins within the existing booking
3. The proposed booking’s start date begins before the existing booking and ends after it

Normally, I would structure a conditional around the piece of data being manipulated. To examine if, say, the proposed start date begins within the existing booking, I would describe this as

1. The proposed start date is after the existing start date
&&
2. The proposed start date is before the existing end date

In each case, I would think about the proposed start date and where it exists relative to other data points and write the code as such

```javascript
if (proposedStart > booking.startDate && proposedStart < booking.endDate) { 
     ... 
}
```

This code is not intuitive to understand at a glance. Because I was actively thinking about my imminent refactor, I asked myself, “How can I write this code to telegraph its intention to me before I have to analyze it?” That’s when I realized that I could manipulate the logic of the condition to illustrate its intent to me. I realized that by adjusting the conditions I could leverage the appearance of the code to suggest its intention to my future self. In this case, where the conditionals examine whether the proposed booking’s start date begins within the existing booking, I manipulated the operators to position the start date within the existing booking as follows:

```javascript
if (booking.startDate < proposedStart && proposedStart < booking.endDate) { 
     ... 
}
```

In this way, I’m “drawing” the code as a representation of my logic, so that readers experience the code as that logic on one subconscious level. Because our minds process input from a myriad of stimuli in the subconscious level, I felt satisfied that that tweak would aid in writing code that communicates its intention.

Give it a shot!