# Check Yourself Chess

A personal chess application that coaches and analyzes your chess through previous games. 

## Overview
## Features
## Tech Stack
- Vue and TypeScript frontend
    - Board, Drills, Reports, Stockfish WASM
- Supabase
    - Postgres (games, positions, mistakes), auth
- Edge Functions
    - chess.com fetch and Claude API calls
- (later) Python
    - Bulk Stockfish analysis worker

## Roadmap
1. Pull data from chess.com
2. Create web application
3. Create chess representation
4. Create database to show previous games with chess representation
5. Implement a way to demonstrate the game previously played with forward and back buttons
6. Implement stockfish to gameplay
7. Create at least 4 different levels for stockfish for different levels of difficulty
8. Get real time in-game +,- for the player playing
9. Get analysis of games like chess.com with best moves and worst moves etc.
10. Get personalized things to work on based off of previous games data
11. Create lessons based off of these personalized things and create practice scenarios 