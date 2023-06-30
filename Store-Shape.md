# Store Shape

Below is the proposed store shape for implementing redux to manage front-end state:

```js
store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      },
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  reviews: {
    // When on a single spot, use the spot slice.
    spot: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      [orderedList]: [],
    },
    // When on the user's reviews, use the user slice.
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
    },
  },
  bookings: {
    // When on the user page, use the user slice.
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
    },
    // When on the spot's page, use the spot slice.
    spot: {
      [bookingId]: {
        truncatedBookingData,
      },
    },
    // When on the spot's page and the user is the spot owner, use the spot slice.
    spotAsOwner: {
      [bookingId]: {
        bookingData,
        User: {
          userData
        }
      }
    }
  },
};
```