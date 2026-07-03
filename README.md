import random

# Create board
board = [" " for _ in range(9)]

def print_board():
    print()
    for i in range(3):
        print(f" {board[i*3]} | {board[i*3+1]} | {board[i*3+2]}")
        if i < 2:
            print("---+---+---")
    print()

def show_positions():
    print("Board Positions")
    print(" 1 | 2 | 3")
    print("---+---+---")
    print(" 4 | 5 | 6")
    print("---+---+---")
    print(" 7 | 8 | 9")
    print()

def check_winner(symbol):
    wins = [
        [0,1,2],[3,4,5],[6,7,8],
        [0,3,6],[1,4,7],[2,5,8],
        [0,4,8],[2,4,6]
    ]

    for combo in wins:
        if all(board[i] == symbol for i in combo):
            return True
    return False

def board_full():
    return " " not in board

players = [
    ("Player 1", "X"),
    ("Player 2", "O")
]

show_positions()

round_number = 0

while True:

    print_board()

    first = round_number % 2
    second = 1 - first

    first_name, first_symbol = players[first]
    second_name, second_symbol = players[second]

    print(f"----- {first_name} rolls first -----")

    while True:
        input(f"{first_name}, press Enter to roll...")
        roll1 = random.randint(1, 6)
        print(f"{first_name} rolled {roll1}")

        input(f"{second_name}, press Enter to roll...")
        roll2 = random.randint(1, 6)
        print(f"{second_name} rolled {roll2}")

        if roll1 > roll2:
            winner_name = first_name
            winner_symbol = first_symbol
            break

        elif roll2 > roll1:
            winner_name = second_name
            winner_symbol = second_symbol
            break

        else:
            print("\nTie! Roll again.\n")

    print(f"\n{winner_name} won the dice roll!")

    while True:
        try:
            pos = int(input(f"{winner_name}, choose a position (1-9): ")) - 1

            if pos < 0 or pos > 8:
                print("Invalid position.")

            elif board[pos] != " ":
                print("That position is already taken.")

            else:
                board[pos] = winner_symbol
                break

        except ValueError:
            print("Enter a number from 1 to 9.")

    if check_winner("X"):
        print_board()
        print("Player 1 (X) wins!")
        break

    if check_winner("O"):
        print_board()
        print("Player 2 (O) wins!")
        break

    if board_full():
        print_board()
        print("It's a draw!")
        break

    round_number += 1
