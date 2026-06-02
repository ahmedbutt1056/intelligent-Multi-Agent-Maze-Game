# Question 1: Intelligent Multi-Agent Maze Game

## Project Overview
This project is a turn-based AI maze game that combines multiple Artificial Intelligence techniques in one playable system. The game includes maze generation, AI-based player movement, monster pathfinding, coin placement, exits, scoring, and performance analysis.

## Main Features
- Maze generation using DFS, BFS, and Prim’s Algorithm
- Human player and AI player movement
- AI player decision-making using Minimax with Alpha-Beta Pruning
- Monster chasing system using A* or Uniform Cost Search
- Coin placement using Constraint Satisfaction Problem rules
- Exit system that unlocks after a fixed number of turns
- Turn-based game flow
- Algorithm comparison and analysis

## AI Techniques Used

### 1. Maze Generation
The maze is generated using search-based techniques:
- DFS creates long corridors and more dead ends
- BFS creates more open maze structures
- Prim’s Algorithm creates a balanced maze

### 2. Minimax with Alpha-Beta Pruning
The AI player uses Minimax to choose the best move. Alpha-Beta Pruning improves Minimax by avoiding unnecessary branches and reducing search time.

### 3. Monster Pathfinding
The monster targets the player with the higher score and moves using:
- A* Search with Manhattan distance heuristic
- OR Uniform Cost Search

### 4. CSP Coin Placement
Coins are placed using constraints:
- Coins cannot be placed on walls
- Coins cannot be placed on players
- Coins should maintain minimum distance from each other
- Coins should be spread across the maze

## Turn System
Each turn follows this order:
1. Human player moves
2. AI player moves
3. Monster moves
4. Coins are updated
5. Turn counter increases

## Analysis Performed
The project compares:
- Minimax vs Alpha-Beta Pruning
- A* vs UCS
- CSP coin placement vs random coin placement
- DFS vs BFS vs Prim’s maze generation

## Expected Output
The final output is a playable and visualizable maze game where AI agents make intelligent decisions using different AI algorithms.
