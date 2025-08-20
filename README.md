def start_game():
    print("Welcome to the Text Adventure!")
    print("You find yourself in a dark cave. There are two paths ahead.")
    cave_entrance()

def cave_entrance():
    print("\n Do you take the left path or the right path?")
    choice = input("Enter 'left' or 'right': ").lower()

    if choice == "left":
        left_path()
    elif choice == "right":
        right_path()
    else:
        print("Invalid choice. Please choose 'left' or 'right'.")
        cave_entrance()

def left_path():
    print("\nYou enter a narrow passage. You hear a faint dripping sound.")
    print("You see a glowing mushroom and a rusty key on the ground.")
    print("Do you pick up the key or eat the mushroom?")
    choice = input("Enter 'key' or 'mushroom': ").lower()

    if choice == "key":
        print("You pick up the rusty key. It feels heavy in your hand.")
        # You could add inventory management here
        print("You continue deeper into the passage...")
        # Lead to another scene
    elif choice == "mushroom":
        print("You eat the glowing mushroom. You feel a strange energy surge through you, then everything goes black.")
        print("Game Over!")
    else:
        print("Invalid choice. Please choose 'key' or 'mushroom'.")
        left_path()

def right_path():
    print("\nYou enter a large cavern with ancient carvings on the walls.")
    print("In the center, there's a shimmering portal.")
    print("Do you enter the portal or examine the carvings?")
    choice = input("Enter 'portal' or 'carvings': ").lower()

    if choice == "portal":
        print("You step into the portal and are transported to a beautiful, sunlit meadow.")
        print("Congratulations! You found a way out of the cave!")
        print("You Win!")
    elif choice == "carvings":
        print("You examine the carvings and learn about an ancient civilization.")
        print("You feel a sense of wonder, but realize you're still trapped in the cave.")
        cave_entrance() # Return to a previous state
    else:
        print("Invalid choice. Please choose 'portal' or 'carvings'.")
        right_path()

# Start the game
start_game()
