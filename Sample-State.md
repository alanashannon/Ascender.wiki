```
{
    entities: {
        projects: {
            1: {
                id: 1, 
                title: "Art project",
                categoryId: 2,
                authorId: 10, 
                location: "San Francisco", 
                description: "Making great art", 
                endDate: 01/01/2021, 
                campaign: "I am funding my art project", 
                fundingGoal: 1000, 
                amountPledged: 100, 
                risks: "lead poisoning",
            },
            2: {
                id: 2,
                title: "Quartet Concert",
                categoryId: 3,
                authorId: 15,
                location: "New York",
                description: "Playing in Carnegie Hall",
                endDate: 02 / 01 / 2021,
                campaign: "We've been practicing a lot",
                fundingGoal: 10000,
                amountPledged: 1000,
                risks: "covid-19",
            }
        },

        users: {
            10: {
                id: 10, 
                name: "John Smith", 
                email: "john@smith.net", 
                location: "San Mateo", 
                biography: "I am an artist in the bay area",
            }, 
            15: {
                id: 15,
                name: "Itzhak Perlman",
                email: "itzhak@juilliard.io",
                location: "New York",
                biography: "I am a great violinist",
            },
            20: {
                id: 20,
                name: "Nancy Hall",
                email: "nancy@aim.com",
                location: "New Jersey",
                biography: "I love art of all kinds",
            }
        },

        categories: {
            2: {
                id: 2, 
                categoryName: art
            },
            3: {
                id: 3,
                categoryName: music
            }
        }

        rewards: {
            5: {
                id: 5, 
                projectId: 1, 
                title: "Personal portrait painting", 
                description: "I will paint a portrait of you", 
                pledgeAmount: 200, 
            },
            8: {
                id: 8,
                projectId: 2,
                title: "Signed vinyl of our album",
                description: "The Juilliard Quartet with Itzhak Perlman",
                pledgeAmount: 100, 
            }
        }

        backings: {
            3: {
                id: 3, 
                backerId: 20, 
                backingAmount: 100, 
                rewardId: 8, 
                projectId: 2,
            }
        }
    },

    errors: {
        login: ["Invalid email/password"],
        projectForm: ["Title can't be blank"],
    }, 

    session: {
        currentUserId: 20
    }
}
```