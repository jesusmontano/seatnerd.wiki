```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'john123',
                email: 'john@gmail.com'
            },
            2: {
                id: 2,
                username: 'bob345',
                email: 'bob.smith@gmail.com'
            },
        },
        venues: {
            1: {
                id: 1,
                name: 'Staples Center',
                city: 'Los Angeles',
                state: 'California',
            },
            2: {
                id: 2,
                name: 'Oracle Arena',
                city: 'Oakland',
                state: 'California',
            },
        },
        teams: {
            1: {
                id: 1,
                name: 'Los Angeles Lakers'
            },
            2: {
                id: 2,
                name: 'Golden State Warriors'
            }
        },
        tickets: {
            1: {
                id: 1,
                owner_id: 2,
                venue_id: 1,
                event_id: 1,
                price: 54.99,
                row: 34,
                section: 6 
            },
            2: {
                id: 2,
                owner_id: 1,
                venue_id: 1,
                event_id: 1,
                price: 23.49,
                row: 16,
                section: 24 
            },
        },
        events: {
            1: {
                date: 12-25-2020,
                home_team_id: 1,
                away_team_id: 2,
                venue_id: 1,
                sport: 'Basketball'
            },
        },
    }
    errors: {
        session: [],
    },
    session: {
        id: 1,
    },
    ui: {
        modal: null,
    },
    results: {
        0: {
            id: 1,
            name: 'Los Angeles Lakers'
        },
    },
}