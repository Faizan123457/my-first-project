"""
Mini Ludo (Console)
-------------------
Rules (simplified):
- 2–4 players. Each has ONE token (to keep the code small & clear).
- Roll a 6 to leave base and enter the board at your start square.
- Rolling a 6 grants an extra turn.
- Landing on another player's token sends them back to base (capture),
  except on safe squares (all start squares are safe).
- You must roll the exact steps to reach HOME.
- First player to reach HOME wins.

Controls:
- Press ENTER to roll the die on your turn.
"""

import random
from typing import List, Dict, Optional

TRACK_LEN = 28  # circular track cells
PLAYERS_MIN, PLAYERS_MAX = 2, 4

# Each player has a start offset around the ring.
START_OFFSETS = {
    0: 0,            # Player A
    1: TRACK_LEN // 4,   # Player B
    2: TRACK_LEN // 2,   # Player C
    3: 3 * TRACK_LEN // 4,  # Player D
}

SAFE_SQUARES = set(START_OFFSETS.values())  # all starts are safe squares

class TokenState:
    BASE = -1    # not on board
    HOME = -2    # finished

class Player:
    def __init__(self, name: str, idx: int):
        self.name = name
        self.idx = idx
        self.start = START_OFFSETS[idx]
        self.pos = TokenState.BASE  # -1 base, 0..TRACK_LEN-1 board, -2 home

    def on_board(self) -> bool:
        return self.pos >= 0

    def at_base(self) -> bool:
        return self.pos == TokenState.BASE

    def at_home(self) -> bool:
        return self.pos == TokenState.HOME

    def board_distance_to_home(self, target_home_index: int) -> int:
        """
        Distance along the ring from current pos to the player's home gate.
        We define home gate as (start - 1) % TRACK_LEN for exact-finish logic.
        """
        if not self.on_board():
            return 0
        if target_home_index >= self.pos:
            return target_home_index - self.pos
        return TRACK_LEN - (self.pos - target_home_index)

def roll_die() -> int:
    return random.randint(1, 6)

def next_pos(curr: int, steps: int) -> int:
    return (curr + steps) % TRACK_LEN

def render_board(players: List[Player]) -> None:
    """
    Simple linear rendering of ring positions 0..TRACK_LEN-1.
    Shows initials of players on occupied squares and marks safe squares (*).
    """
    occupancy: Dict[int, List[str]] = {}
    for p in players:
        if p.on_board():
            occupancy.setdefault(p.pos, []).append(p.name[0].upper())

    cells = []
    for i in range(TRACK_LEN):
        label = f"{i:02d}"
        if i in SAFE_SQUARES:
            label = f"*{i:02d}"  # mark safe
        if i in occupancy:
            label = "".join(occupancy[i])
        cells.append(f"{label:>3}")
    print("Track:", " ".join(cells))

    status = []
    for p in players:
        if p.at_base():
            status.append(f"{p.name}: BASE")
        elif p.at_home():
            status.append(f"{p.name}: HOME")
        else:
            status.append(f"{p.name}: {p.pos}")
    print("Status:", " | ".join(status))

def can_move(player: Player, die: int) -> bool:
    if player.at_home():
        return False
    if player.at_base():
        return die == 6
    # Exact finish rule: home gate is the cell just before start.
    home_gate = (player.start - 1) % TRACK_LEN
    dist = player.board_distance_to_home(home_gate)
    # If exactly at gate and die==1, you go HOME.
    return True if dist >= die else (dist == die - 1)

def apply_move(player: Player, die: int, players: List[Player]) -> Optional[str]:
    """
    Move token according to die. Returns a descriptive message.
    """
    # Enter board from base
    if player.at_base():
        if die == 6:
            player.pos = player.start
            return f"{player.name} enters the board at {player.start}."
        else:
            return f"{player.name} needs a 6 to enter."

    # Already at home
    if player.at_home():
        return f"{player.name} is already HOME."

    # Movement and exact-finish handling
    home_gate = (player.start - 1) % TRACK_LEN
    dist = player.board_distance_to_home(home_gate)

    if dist >= die:
        # Simple move along ring
        player.pos = next_pos(player.pos, die)
        landed = player.pos
        # Capture if enemy present and not safe
        if landed not in SAFE_SQUARES:
            for other in players:
                if other is not player and other.pos == landed:
                    other.pos = TokenState.BASE
                    return f"{player.name} moves to {landed} and CAPTURES {other.name}!"
        return f"{player.name} moves to {landed}."
    else:
        # If dist == die - 1, exact step takes you HOME from home gate + 1
        if dist == die - 1:
            player.pos = TokenState.HOME
            return f"{player.name} reaches HOME! 🏁"
        # Otherwise cannot move (would overshoot)
        return f"{player.name} cannot finish (needs exact roll)."

def play_game():
    print("=== Mini Ludo (Console) ===")
    while True:
        try:
            n = int(input(f"How many players ({PLAYERS_MIN}-{PLAYERS_MAX})? "))
            if PLAYERS_MIN <= n <= PLAYERS_MAX:
                break
            print("Please enter a valid number of players.")
        except ValueError:
            print("Enter a number.")

    players: List[Player] = []
    default_names = ["Alice", "Bob", "Charlie", "Diana"]
    for i in range(n):
        name = input(f"Name for Player {i+1} (default {default_names[i]}): ").strip()
        players.append(Player(name or default_names[i], i))

    print("\nStart squares (safe):", ", ".join(str(START_OFFSETS[i]) for i in range(n)))
    print("You need a 6 to enter. 6 gives another turn. Exact roll required to reach HOME.")
    print("Safe squares are marked with *. Captures send tokens back to BASE.\n")

    turn = 0
    winner: Optional[Player] = None

    while not winner:
        current = players[turn % n]
        if current.at_home():
            turn += 1
            continue

        print("\n" + "-" * 50)
        render_board(players)
        input(f"\n{current.name}'s turn. Press ENTER to roll the die...")
        die = roll_die()
        print(f"{current.name} rolled a {die}.")

        if can_move(current, die):
            msg = apply_move(current, die, players)
            print(msg)
            if current.at_home():
                winner = current
        else:
            if current.at_base():
                print(f"{current.name} needs a 6 to enter.")
            else:
                print(f"{current.name} cannot move with {die}.")

        # Extra turn on 6 (only if not already won)
        if die == 6 and not (winner is current):
            print(f"{current.name} rolled a 6 and gets another turn!")
        else:
            turn += 1

    print("\n" + "=" * 50)
    print(f"🎉 {winner.name} WINS! Thanks for playing Mini Ludo.")
    print("=" * 50)

if __name__ == "__main__":
    play_game()
