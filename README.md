# Inspiration Board README.md

## Problem Statement

Teams, classes and friend groups like to share quick notes of encouragement, ideas and inspiration, but those notes end up scattered across chats and sticky notes. Inspiration Board gives everyone one place to do it. You create a board, other people add short cards to it, and anyone can "+1" the cards they like.

- **Boards:** create a board with a title and an owner, see all boards, and pick one to open.
- **Cards:** add short messages to a board, like a card with +1, and delete cards you no longer need.
- **Board images:** upload a background image to make a board feel like its own space, and remove it at any time.

**Who it's for:** classmates, teams, clubs and friends who want a simple, shared wall of positive messages.

### Inputs and outputs

- **Inputs:** a board title and owner, card messages, +1 clicks, and an optional background image for a board.
- **Output 1:** a list of all boards, with the selected board highlighted.
- **Output 2:** the selected board's cards, each with its message and +1 count, sortable by ID, alphabetically or by number of +1s.
- **Output 3:** a board shown with its uploaded background image.

## MVP Feature Set

1. **Boards** (the core)
   - See all boards when the page loads
   - Create a board with a title and an owner. Both fields are required, and the form shows an error if one is missing
   - Hide or show the new board form
   - Select a board to see its cards
   - Delete a board and all of its cards
2. **Cards**
   - See all cards for the selected board
   - Create a card with a message. The message is required and has a maximum length, and the form shows an error if it is empty or too long
   - Click +1 to add a like to a card
   - Click X to delete a card
3. **Board image upload**
   - Upload a background image for a board (multipart/form-data)
   - The file is saved in object storage, and the database stores only its URL
   - The image shows behind the board, and the user can delete it

### Potential Additional Features

1. **Sort cards:** let the user sort cards by ID, alphabetically, or by number of +1s.
2. **Team notifications:** send a message to the team's channel every time a new card is made.
3. **Automated testing in the git workflow:** run the frontend and backend tests on every pull request.
4. **Search cards:** filter the selected board's cards by a search term.

## Draft Technology Choices

- **Backend:** Python, Flask (REST API), SQLAlchemy, Flask-Migrate
- **Frontend:** React, with Axios for API calls
- **Database:** PostgreSQL
- **File storage:** object storage for board background images
- **Tests:** pytest (backend), React Testing Library (frontend)
- **CI:** GitHub Actions, tests run on every pull request

## Additional content

### System overview

```mermaid
flowchart LR
  U["User's browser<br/>React"]
  API["Flask API<br/>Python"]
  DB[("PostgreSQL<br/>boards and cards")]
  OS[("Object storage<br/>board images")]
  CH["Team channel<br/>new card messages"]
  U -->|"Axios REST calls"| API
  API --> DB
  API --> OS
  API -.->|"stretch"| CH
```

### User flow: boards (feature 1)

```mermaid
flowchart TD
  A["Page loads"] --> B["App gets all boards"]
  B --> C["Board list shows"]
  C --> D{"Create a new board?"}
  D -->|"Yes"| E["Show the new board form"]
  E --> F["Enter title and owner"]
  F --> G{"Both fields filled in?"}
  G -->|"No"| H["Form shows an error"]
  H --> F
  G -->|"Yes"| I["POST the board"]
  I --> C
  D -->|"No"| J["User selects a board"]
  J --> K["App gets that board's cards"]
  C --> L["User deletes a board"]
  L --> M["Board and its cards are removed"]
  M --> C
```

### User flow: cards (feature 2)

```mermaid
flowchart TD
  A["Board is selected"] --> B["Card list shows"]
  B --> C["User types a message"]
  C --> D{"Message valid?"}
  D -->|"No"| E["Form shows an error"]
  E --> C
  D -->|"Yes"| F["POST the card"]
  F --> B
  B --> G["User clicks +1"]
  G --> H["PUT like, count goes up"]
  H --> B
  B --> I["User clicks X"]
  I --> J["DELETE the card"]
  J --> B
```

### User flow: board image upload (feature 3)

```mermaid
sequenceDiagram
  actor U as User
  participant FE as React (ImageUpload)
  participant API as Flask API
  participant OS as Object storage
  participant DB as PostgreSQL
  U->>FE: Choose an image and click Upload
  FE->>API: POST /boards/<board_id>/image (multipart/form-data)
  API->>OS: Save the file
  OS-->>API: Image URL
  API->>DB: Save the URL on the board
  API-->>FE: Updated Board with image_url
  FE-->>U: Board shows the background image
  U->>FE: Click Remove image
  FE->>API: DELETE /boards/<board_id>/image
  API->>OS: Delete the file
  API->>DB: Clear image_url
  API-->>FE: Updated Board without image_url
```

### ERD (draft)

```mermaid
erDiagram
    BOARDS ||--o{ CARDS : has

    BOARDS {
        int board_id PK
        string title
        string owner
        string image_url "null if no image"
    }
    CARDS {
        int card_id PK
        int board_id FK
        string message
        int likes_count "starts at 0"
    }
```

### Example JSON responses

Board:

```json
{
  "id": 1,
  "title": "Pick-me-ups",
  "owner": "Shameka",
  "image_url": null
}
```

Card:

```json
{
  "id": 1,
  "board_id": 1,
  "message": "You've got this!",
  "likes_count": 88
}
```

### Routes

| Path | Method | Description | Request body | Response body |
|---|---|---|---|---|
| `/boards` | GET | Gets all boards | – | JSON list of Board objects |
| `/boards` | POST | Creates a new board | `{ "title": "...", "owner": "..." }` | New Board object |
| `/boards/<board_id>` | GET | Gets one board | – | Board object |
| `/boards/<board_id>` | DELETE | Deletes a board and its cards | – | Success message |
| `/boards/<board_id>/cards` | GET | Gets all cards for a board | – | JSON list of Card objects |
| `/boards/<board_id>/cards` | POST | Creates a card on a board | `{ "message": "..." }` | New Card object |
| `/cards/<card_id>` | DELETE | Deletes a card | – | Success message |
| `/cards/<card_id>/like` | PUT | Adds one like to a card | – | Updated Card object |
| `/boards/<board_id>/image` | POST | Uploads a board background image | Image file (multipart/form-data) | Updated Board with `image_url` |
| `/boards/<board_id>/image` | DELETE | Deletes a board background image | – | Updated Board without `image_url` |

### Frontend components

```mermaid
flowchart TD
  App["App.jsx<br/>state: boards, selectedBoard, showBoardForm"]
  App --> NBF["NewBoardForm.jsx"]
  App --> Board["Board.jsx"]
  Board --> IU["ImageUpload.jsx"]
  Board --> NCF["NewCardForm.jsx"]
  Board --> CL["CardList.jsx"]
  CL --> Card["Card.jsx"]
```

State and props are subject to change.

| Component | State | Props |
|---|---|---|
| `App.jsx` | boards, selectedBoard, showBoardForm | – |
| `Board.jsx` | cards | board, onBoardSelect |
| `NewBoardForm.jsx` | title, owner, error | createNewBoard |
| `CardList.jsx` | searchTerm, sortBy | cards, onCardLike, onCardDelete |
| `NewCardForm.jsx` | message, error | onCardCreate |
| `Card.jsx` | – | card, onLike, onDelete |
| `ImageUpload.jsx` | selectedFile, uploading, error | boardId, onImageUpload |

### Team tasks

**Board frontend (Shameka)**
- Create `App.jsx`, `Board`, and `NewBoardForm`
- Display all boards, select a board, delete a board
- Hide and show the board form
- Board API calls with Axios
- Board form validation and errors
- Component tests

**Card frontend (Porselvi)**
- Create `CardList`, `NewCardForm`, and `Card`
- Display the selected board's cards
- Card deletion and the +1 button
- Card API calls with Axios
- Card form validation and errors
- Component tests

**Board backend and image upload backend (Rahma)**
- Review the database and generate new migrations
- CREATE a board, READ all boards, READ one board, DELETE a board
- Board endpoint tests and validation
- Image upload and delete endpoints, object storage integration

**Card backend and image upload frontend (teammate)**
- CREATE a card, READ a board's cards, DELETE a card, UPDATE the +1 count
- Card endpoint tests and validation
- Create the `ImageUpload` component and connect the image URL to the frontend

### Design decisions

- **Deleting a board deletes its cards.** Cards cannot exist without a board, so the delete cascades.
- **Images stay in object storage.** The database only stores the image URL, so the boards table stays small.
- **Likes are a counter on the card.** `+1` is a PUT that adds one to `likes_count` and returns the updated card.
- **Validation happens twice.** The forms check input before sending, and the API checks it again and returns a 400 with an error message.
- **Sorting happens in the frontend.** The API returns cards in ID order, and `CardList` sorts them by the user's choice.

### Stretch tables (not in the MVP diagram)

- **Team notifications:** add a `notifications` table or a config value for the channel webhook, and post a message when a card is created.
- **Card authors:** add an `author` column to `cards` if we want to show who wrote each card.
