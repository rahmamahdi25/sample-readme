# Inspiration Board — Frontend

This is the React frontend for Inspiration Board. The Flask API lives in the backend repo: `inspiration-board-backend`.

## Problem Statement

Teams, classes and friend groups like to share quick notes of encouragement, ideas and inspiration, but those notes end up scattered across chats and sticky notes. Inspiration Board gives everyone one place to do it. You create a board, other people add short cards to it, and anyone can "+1" the cards they like.

This repo is everything the user sees and clicks. It calls the backend API with Axios and keeps the page in sync with the database.

- **Boards:** see all boards, create a board, pick one to open, and delete it.
- **Cards:** add short messages to the selected board, +1 the ones you like, and delete them with the X.
- **Board images:** upload a background image for a board and remove it.

**Who it's for:** classmates, teams, clubs and friends who want a simple, shared wall of positive messages.

### Inputs and outputs

- **Inputs:** clicks and form entries: a board title and owner, card messages, +1 clicks, X clicks, and an image file.
- **Output 1:** a list of all boards, with the selected board highlighted.
- **Output 2:** the selected board's cards, each with its message, +1 count and delete button.
- **Output 3:** the selected board shown with its background image.

## MVP Feature Set

1. **Boards**
   - Load and show all boards when the page opens
   - `NewBoardForm`: title and owner are both required, and the form shows an error if one is missing
   - A button hides and shows the new board form
   - Click a board to select it and load its cards
   - Delete a board
2. **Cards**
   - Show the selected board's cards
   - `NewCardForm`: the message is required and has a maximum length, and the form shows an error if it is empty or too long
   - +1 button adds a like and updates the count on screen
   - X button deletes the card
3. **Board image upload**
   - `ImageUpload`: choose an image file and upload it, with a loading state while it uploads
   - The board shows the image as its background
   - Remove the image

### Potential Additional Features

1. **Sort cards:** a dropdown to sort by ID, alphabetically, or by number of +1s.
2. **Search cards:** filter the selected board's cards by a search term.
3. **Automated tests on every pull request** with GitHub Actions.

## Draft Technology Choices

- **Framework:** React (JavaScript, JSX), built with Vite
- **API calls:** Axios, with the backend URL in an environment variable
- **Styling:** plain CSS, one file per component
- **Tests:** Vitest and React Testing Library
- **CI:** GitHub Actions, tests run on every pull request
- **Hosting:** to be decided (for example Render, Netlify or Vercel)

## Additional content

### Project directory

```
inspiration-board-frontend/
├── .github/
│   └── workflows/
│       └── test.yml            # runs the tests on every pull request
├── public/
├── src/
│   ├── api/
│   │   ├── client.js           # Axios instance with the backend base URL
│   │   ├── boardApi.js         # getBoards, createBoard, deleteBoard
│   │   ├── cardApi.js          # getCards, createCard, deleteCard, likeCard
│   │   └── imageApi.js         # uploadBoardImage, deleteBoardImage
│   ├── components/
│   │   ├── Board.jsx
│   │   ├── Board.css
│   │   ├── NewBoardForm.jsx
│   │   ├── NewBoardForm.css
│   │   ├── CardList.jsx
│   │   ├── CardList.css
│   │   ├── Card.jsx
│   │   ├── Card.css
│   │   ├── NewCardForm.jsx
│   │   ├── NewCardForm.css
│   │   ├── ImageUpload.jsx
│   │   └── ImageUpload.css
│   ├── tests/
│   │   ├── App.test.jsx
│   │   ├── NewBoardForm.test.jsx
│   │   ├── CardList.test.jsx
│   │   ├── Card.test.jsx
│   │   ├── NewCardForm.test.jsx
│   │   └── ImageUpload.test.jsx
│   ├── App.jsx                 # holds boards and the selected board
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── .env                        # VITE_BACKEND_URL (not committed)
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

### How the frontend talks to the backend

```mermaid
flowchart LR
  subgraph Browser
    App["App.jsx"]
    API["src/api/<br/>Axios calls"]
  end
  BE["Flask API<br/>inspiration-board-backend"]
  App --> API
  API -->|"REST calls"| BE
  BE -->|"JSON"| API
  API --> App
```

### User flow: boards (feature 1)

```mermaid
flowchart TD
  A["Page loads"] --> B["App calls getBoards"]
  B --> C["Board list shows"]
  C --> D{"Create a new board?"}
  D -->|"Yes"| E["Show NewBoardForm"]
  E --> F["Enter title and owner"]
  F --> G{"Both fields filled in?"}
  G -->|"No"| H["Form shows an error"]
  H --> F
  G -->|"Yes"| I["createBoard, then add it to state"]
  I --> C
  D -->|"No"| J["User clicks a board"]
  J --> K["selectedBoard is set, getCards runs"]
  C --> L["User deletes a board"]
  L --> M["deleteBoard, then remove it from state"]
  M --> C
```

### User flow: cards (feature 2)

```mermaid
flowchart TD
  A["Board is selected"] --> B["CardList shows the cards"]
  B --> C["User types a message"]
  C --> D{"Message valid?"}
  D -->|"No"| E["NewCardForm shows an error"]
  E --> C
  D -->|"Yes"| F["createCard, then add it to state"]
  F --> B
  B --> G["User clicks +1"]
  G --> H["likeCard, then update that card in state"]
  H --> B
  B --> I["User clicks X"]
  I --> J["deleteCard, then remove it from state"]
  J --> B
```

### User flow: board image upload (feature 3)

```mermaid
flowchart TD
  A["Board is selected"] --> B["User chooses an image in ImageUpload"]
  B --> C["User clicks Upload"]
  C --> D["uploading = true"]
  D --> E["uploadBoardImage sends multipart/form-data"]
  E -->|"Error"| F["ImageUpload shows the error"]
  E -->|"Success"| G["onImageUpload updates the board in state"]
  G --> H["Board shows the background image"]
  H --> I["User clicks Remove image"]
  I --> J["deleteBoardImage, board updates in state"]
```

### Components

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

### API calls this repo makes

| Function | Method and path | Used by |
|---|---|---|
| `getBoards` | GET `/boards` | `App` |
| `createBoard` | POST `/boards` | `NewBoardForm` |
| `deleteBoard` | DELETE `/boards/<board_id>` | `App` |
| `getCards` | GET `/boards/<board_id>/cards` | `Board` |
| `createCard` | POST `/boards/<board_id>/cards` | `NewCardForm` |
| `deleteCard` | DELETE `/cards/<card_id>` | `Card` |
| `likeCard` | PUT `/cards/<card_id>/like` | `Card` |
| `uploadBoardImage` | POST `/boards/<board_id>/image` | `ImageUpload` |
| `deleteBoardImage` | DELETE `/boards/<board_id>/image` | `ImageUpload` |

Full request and response shapes are in the backend README.

### Team tasks

**Board frontend (Shameka)**
- Create `App.jsx`, `Board`, and `NewBoardForm`
- Display all boards, select a board, delete a board
- Hide and show the board form
- Board API calls in `boardApi.js`
- Board form validation and errors
- Component tests

**Card frontend (Porselvi)**
- Create `CardList`, `NewCardForm`, and `Card`
- Display the selected board's cards
- Card deletion and the +1 button
- Card API calls in `cardApi.js`
- Card form validation and errors
- Component tests

**Image upload frontend (teammate)**
- Create the `ImageUpload` component and `imageApi.js`
- Show the uploaded image as the board background

### Getting started

```bash
npm install
echo "VITE_BACKEND_URL=http://localhost:5000" > .env
npm run dev      # start the app
npm test         # run the tests
```

### Design decisions

- **Boards live in `App`.** `App` owns the board list and the selected board, and passes handlers down as props.
- **Cards live in `Board`.** Cards load when a board is selected, and `CardList` and `Card` only display them and call handlers.
- **All API calls go through `src/api/`.** Components never call Axios directly, so the base URL and error handling are in one place.
- **State updates after the API answers.** We update state with what the backend returns, so the screen matches the database.
- **Forms validate before sending.** The backend checks again, and the form shows the backend's error message if it fails.
- **Sorting and search happen here.** The API returns cards in ID order, and `CardList` sorts and filters them.
