import tkinter as tk
from tkinter import messagebox
import string
import secrets

def generate_password():
    try:
        length = int(length_entry.get())
        if length <= 0:
            raise ValueError("Length must be positive.")
    except ValueError:
        messagebox.showerror("Invalid Input", "Please enter a valid positive number for length.")
        return

    char_pool = ""
    if letters_var.get():
        char_pool += string.ascii_letters
    if numbers_var.get():
        char_pool += string.digits
    if symbols_var.get():
        char_pool += string.punctuation

    if not char_pool:
        messagebox.showerror("Error", "Select at least one character type.")
        return

    password_chars = []
    if letters_var.get():
        password_chars.append(secrets.choice(string.ascii_letters))
    if numbers_var.get():
        password_chars.append(secrets.choice(string.digits))
    if symbols_var.get():
        password_chars.append(secrets.choice(string.punctuation))

    # Fill the rest of the password
    while len(password_chars) < length:
        password_chars.append(secrets.choice(char_pool))

    # Shuffle to avoid predictable placement
    secrets.SystemRandom().shuffle(password_chars)
    password = ''.join(password_chars)

    password_entry.delete(0, tk.END)
    password_entry.insert(0, password)

def copy_to_clipboard():
    password = password_entry.get()
    if password:
        root.clipboard_clear()
        root.clipboard_append(password)
        messagebox.showinfo("Copied", "Password copied to clipboard!")
    else:
        messagebox.showwarning("No Password", "Generate a password first.")

root = tk.Tk()
root.title("Advanced Password Generator")
root.geometry("400x300")

tk.Label(root, text="Password Length:").pack(pady=5)
length_entry = tk.Entry(root)
length_entry.pack(pady=5)

letters_var = tk.BooleanVar(value=True)
numbers_var = tk.BooleanVar(value=True)
symbols_var = tk.BooleanVar(value=True)

tk.Checkbutton(root, text="Include Letters", variable=letters_var).pack(anchor="w", padx=20)
tk.Checkbutton(root, text="Include Numbers", variable=numbers_var).pack(anchor="w", padx=20)
tk.Checkbutton(root, text="Include Symbols", variable=symbols_var).pack(anchor="w", padx=20)

# Generate button
tk.Button(root, text="Generate Password", command=generate_password).pack(pady=10)

password_entry = tk.Entry(root, width=40)
password_entry.pack(pady=5)

tk.Button(root, text="Copy to Clipboard", command=copy_to_clipboard).pack(pady=10)

root.mainloop()