# Purpose

The `chessClient` component contains the chess board itself and the chess logic. Two JavaScript libraries are used to achieve this, [chessboardjs](https://chessboardjs.com/) and [chessjs](https://github.com/jhlywa/chess.js).

## ChessBoardJS

[ChessboardJS](https://chessboardjs.com/) is used to create the chessboard itself. If a developer seeks to alter styling to the chess board they will have to do it with this library. POSTS from the [YStemAndChess](https://github.com/YSTEMandChess/app.ystemandchess.com/wiki/YStemAndChess) component come here to alter the chess board. When the chess board has been updated this component will send a POST to the [YStemAndChess](https://github.com/YSTEMandChess/app.ystemandchess.com/wiki/YStemAndChess) to then update the [chessServer](Add url here).

## ChessJS

[ChessJS](https://github.com/jhlywa/chess.js) is a library that can be integrated with [ChessboardJS](https://chessboardjs.com/) to add chess logic to the game.

# Layout

Most of the important code for this component is contained within the `index.js` file. Here the two libraries are utilized to create the chess board with chess logic.

## Environment

All environment variables should be stored in a `.env` file in the root of the `chessClient` component.

