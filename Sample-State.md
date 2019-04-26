```c#
{
    entities: { 
        users: {
            1: {
                id: 1,
                username: "timTat",
                firstName: "Tim",
                location: "San Francisco",
                country: "United States"
            },
            3: {
                id: 3,
                username: "frankthetank",
                firstName: "Jim",
                location: "San Francisco",
                country: "United States"
            },
            8: {
                id: 8,
                username: "bullsfan",
                firstName: "Jordan",
                location: "San Francisco",
                country: "United States"
            },
            14: {
                id: 14,
                username: "diverchick",
                firstName: "Leesa",
                location: "San Francisco",
                country: "United States"
            }
        },
        reviews: {
            1: {
                id: 1,
                userId: 3,
                beerId: 7,
                breweryId: 19,
                venueId: 9
            },
            3: {
                id: 3,
                userId: 6,
                beerId: 17,
                breweryId: 22,
                venueId: 8
            },
            4: {
                id: 4,
                userId: 2,
                beerId: 9,
                breweryId: 24,
                venueId: 7
            }
        },
        beers: {
            2: {
                id: 2,
                name: "Lagunitas IPA",
                type: "IPA - American"
            },
            34: {
                id: 34,
                name: "Yuengling Lager",
                type: "Traditional Lager"
            },
            67: {
                id: 67,
                name: "Stone IPA",
                type: "IPA - American"
            }
        },
        breweries: {
            4: {
                id: 4,
                name: "Stone Brewing",
                location: "Escondido, CA United States"
            },
            16: {
                id: 16,
                name: "Boston Beer Company",
                location: "Boston, MA United States"
            },
            19: {
                id: 19,
                name: "Sierra Nevada Brewing Co.",
                location: "Chico, CA United States"
            },
            27: {
                id: 27,
                name: "New Belgium Brewing Company",
                location: "Fort Collins, CO United States"
            }
        },
        venues: {
            1: {
                id: 1,
                name: "Dogfish Head Brewings & Eats",
                location: "320 Rehoboth Ave Rehoboth Beach, DE"
            },
            2: {
                id: 2,
                name: "New Belgium Brewing",
                location: "21 Craven Street Asheville, NC"
            },
            3: {
                id: 3,
                name: "Bottle Logic Brewing",
                location: "1072 N Armando St Anaheim, CA"
            }
        },
        badges: {
            2: {
                id: 2,
                name: "The Good Hop"
            },
            5: {
                id: 5,
                name: "Many of Many"
            },
            8: {
                id: 8,
                name: "Hops on Hops"
            }
        },
        friends: {
            8: {
                id: 8,
                friendedId: 12,
                frienderId: 15
            },
            12: {
                id: 12,
                friendedId: 17,
                frienderId: 5
            },
            14: {
                id: 14,
                friendedId: 2,
                frienderId: 18
            },
            15: {
                id: 15,
                friendedId: 3,
                frienderId: 1
            }
        },
        friendRequests: {
            4: {
                id: 4,
                requestedId: 3,
                requesterId: 1
            },
            6: {
                id: 6,
                requestedId: 3,
                requesterId: 11
            },
            22: {
                id: 22,
                requestedId: 3,
                requesterId: 15
            }
        },
        wishlist: {
            1: {
                id: 1,
                userId: 4,
                beerId: 44
            },
            2: {
                id: 2,
                userId: 3,
                beerId: 24
            }
        },
        favoriteBreweries: {
            1: {
                id: 1,
                userId: 4,
                breweryId: 12
            },
            4: {
                id: 4,
                userId: 8,
                breweryId: 32
            },
            6: {
                id: 6,
                userId: 5,
                breweryId: 7
            },
        },
        userBadges: {
            7: {
                id: 7,
                userId: 4,
                badgeId: 6
            },
            9: {
                id: 9,
                userId: 6,
                badgeId: 8
            },
            12: {
                id: 12,
                userId: 14,
                badgeId: 16
            }
        }
     },
    ui: { 
        loading: true/false 
    },
    errors: {
        signup: ["Must fill in all required fields"],
        login: ["Incorrect username/password combination"],
        beerExists: ["Can only add beers that do not exist"],
        breweryExists: ["Can only add breweries that do not exist"],
        venueExists: ["Can only add venues that do not exist"]
    },
    session: {
        currentUserId: {
            id: 3
    },
        errors: {}
    }
 }
```