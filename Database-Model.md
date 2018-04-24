Every model has an assigned object id: _id

### User

| _id | username | email | display_name | password | places[ ] |
|-----|----------|-------|--------------|----------|-----------|


MVP:

| _id | username | places[ ] |
|-----|----------|-----------|

### Place

| _id | place_name | address |  user_id |
|-----|------------|---------|------------|

### Booking
| _id | start_date | end_date | place_id|
|-----| -----------|----------|---------|
