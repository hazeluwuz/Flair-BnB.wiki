```js
store = {
    session: {},
    spots: {
        allSpots: {
            spotId: {
                spotData,
                reviews:{
                    reviewId: {
                            reviewData,
                            user: {userData for who reviewed}
                        }
                },
            },
        },
        spotDetails: {
            spotId: {
                spotData,
                Images:{
                    ImageId: {
                            imageData,
                        }
                },
                Owner: {
                    OwnerId: {
                            ownerData
                        }
                }
            },
        }
    },
}
```