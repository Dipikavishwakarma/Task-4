# Task-4
import re

def check_password_strength(password):
    """
    Checks the strength of a given password based on length, 
    numbers, special characters, and casing.
    """
    if not password:
        print("Password cannot be empty.")
        return

    # Define the regex pattern for special characters
    special_chars = r"[!@#$%^&*(),.?\":{}|<>]"
    
    # Create a dictionary to store the result of each check
    checks = {
        "Length (min 8 chars)": len(password) >= 8,
        "Includes a number": bool(re.search(r"\d", password)),
        "Includes a special char": bool(re.search(special_chars, password)),
        "Includes an uppercase letter": bool(re.search(r"[A-Z]", password)),
    }

    # 'all()' returns True only if every value in the dictionary is True
    is_password_secure = all(checks.values())

    # Output the report
    print("\n--- Security Report ---")
    for requirement, passed in checks.items():
        symbol = "✔" if passed else "✘"
        print(f"{symbol} {requirement}")

    if is_password_secure:
        print("\nRESULT: Strong Password 💪")
    else:
        print("\nRESULT: Weak Password ⚠️")

def main():
    try:
        user_pass = input("Enter password to check: ")
        check_password_strength(user_pass)
    except KeyboardInterrupt:
        print("\nProgram closed.")

if __name__ == "__main__":
    main()