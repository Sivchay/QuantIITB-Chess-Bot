# Purpose 

QuantIITB ChessBot is a chess engine designed to evaluate and find the best moves under strict compute. 
This project was initially designed for the Winter of Quants 2026 Chess League hosted by Quant Club IITB, 
but due to personal timelines, was not submitted. 
This repo is a continuation of the project with the same rules, but also a personal project to learn about search algorithms. 

# ChessBot Requirements 

**Langauge**: Python 3.11 
<br>

**Libraries**: python-chess 1.11.2 and numpy 2.4 
<br>

**Hardware**: 1 CPU core, 256 MB RAM, no GPU, no network 
<br>

**Time per move**: Round 1 - 0.25 and Round 2 - 0.5s. Round 3 was dropped due to unexpected rule which has not been released 
<br>

**Submission**: At most 100 KB. Original required one file submission, but I'll be creating a second .py file for PSTs and weights 
<br>

**Banned**: Existing engines, pre-trained networks, threads, etc 
<br> 

**AI Use**: AI use is allowed, however team must be able to explain what code does


# Approach 
Current version uses handcrafted rules, including **piece-square tables (PST)**, **move-ordering scoring**, and **game-phase scoring** to adjust PSTs when evaluating positions. 
Key implementations include a **minimax algorithm** and **alpha-beta pruing** to save time on searches. 


