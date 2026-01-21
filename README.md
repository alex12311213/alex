[konvertation von word in pdf.py](https://github.com/user-attachments/files/24779351/konvertation.von.word.in.pdf.py)
import subprocess
import os
import json
import tkinter as tk
from tkinter import messagebox, filedialog
from datetime import datetime
import hashlib

USERS_FILE = "users.json"


#  SECURITY 
def hash_password(password: str) -> str:
    return hashlib.sha256(password.encode("utf-8")).hexdigest()

def is_password_valid(password):
    if len(password) < 6:
        return False
    return any(char.isdigit() for char in password)


#  USERS 
def load_users():
    if not os.path.exists(USERS_FILE):
        return {}
    with open(USERS_FILE, "r", encoding="utf-8") as f:
        return json.load(f)


def save_users(users):
    with open(USERS_FILE, "w", encoding="utf-8") as f:
        json.dump(users, f, indent=4)


def log_new_user(login):
    with open("users.txt", "a", encoding="utf-8") as f:
        f.write(
            f"New user registered:\n"
            f"Login: {login}\n"
            f"Date: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n"
            f"{'-'*35}\n"
        )


#  WORD → PDF
def word_to_pdf(word_path, output_dir=None):
    if not os.path.exists(word_path):
        messagebox.showerror("Error", "Datei hat nicht gefunden.")
        return

    if output_dir is None:
        output_dir = os.path.dirname(word_path) or "."

    command = [
        "soffice",
        "--headless",
        "--convert-to", "pdf",
        "--outdir", output_dir,
        word_path
    ]

    try:
        subprocess.run(command, check=True)
        pdf_path = os.path.join(
            output_dir,
            os.path.splitext(os.path.basename(word_path))[0] + ".pdf"
        )
        messagebox.showinfo("Erfolg", f"PDF schon beriets:\n{pdf_path}")
    except subprocess.CalledProcessError:
        messagebox.showerror("Error", "Konvertierungsfehler .")


#  APP 
class App:
    def __init__(self, root):
        self.root = root
        self.root.title("Word → PDF")
        self.root.geometry("520x340")
        self.root.resizable(False, False)

        self.users = load_users()
        self.current_user = None

        self.show_login()

    def clear(self):
        for widget in self.root.winfo_children():
            widget.destroy()

    #  LOGIN 
    def show_login(self):
        self.clear()

        tk.Label(self.root, text="LOGIN", font=("Arial", 16, "bold")).pack(pady=15)

        tk.Label(self.root, text="Login").pack()
        self.login_entry = tk.Entry(self.root, width=30)
        self.login_entry.pack()

        tk.Label(self.root, text="Password").pack()
        self.pass_entry = tk.Entry(self.root, show="*", width=30)
        self.pass_entry.pack()

        tk.Button(self.root, text="Login", width=30, command=self.login).pack(pady=10)
        tk.Button(self.root, text="Register", width=30, command=self.show_register).pack()

    def login(self):
        login = self.login_entry.get().strip()
        password = self.pass_entry.get().strip()
        hashed = hash_password(password)

        if login in self.users and self.users[login]["password"] == hashed:
            self.current_user = login
            self.show_menu()
        else:
            messagebox.showerror("Error", "Falsche Login oder falsches Passwort")

    #  REGISTER 
    def show_register(self):
        self.clear()

        tk.Label(self.root, text="REGISTRATION", font=("Arial", 16, "bold")).pack(pady=10)

        tk.Label(self.root, text="Login").pack()
        self.login_entry = tk.Entry(self.root, width=30)
        self.login_entry.pack()

        tk.Label(self.root, text="Password").pack()
        self.pass_entry = tk.Entry(self.root, show="*", width=30)
        self.pass_entry.pack()

        tk.Label(self.root, text="Confirm Password").pack()
        self.pass_confirm_entry = tk.Entry(self.root, show="*", width=30)
        self.pass_confirm_entry.pack()

        tk.Button(self.root, text="Register", width=30, command=self.register).pack(pady=10)
        tk.Button(self.root, text="Back to Login", width=30, command=self.show_login).pack()

    def register(self):
        login = self.login_entry.get().strip()
        password = self.pass_entry.get().strip()
        confirm = self.pass_confirm_entry.get().strip()

        if not login or not password:
            messagebox.showerror("Error", "Felder dürfen nicht leer sein.")
            return

        if login in self.users:
            messagebox.showerror("Error", "Benutzer existiert bereits")
            return

        if not is_password_valid(password):
            messagebox.showerror(
                "Error",
                "Das password muss:\n"
                "• Mindestens 6 Zeichen haben\n"
                "• mindestens eine Ziffer haben"
            )
            return

        if password != confirm:
            messagebox.showerror("Error", "Das Password ist falsch ")
            return

        self.users[login] = {
            "password": hash_password(password),
            "created": datetime.now().isoformat()
        }

        save_users(self.users)
        log_new_user(login)

        messagebox.showinfo("Erfolg", "Registrierung erfolgreich")
        self.show_login()

    # MENU 
    def show_menu(self):
        self.clear()

        tk.Label(
            self.root,
            text=f"Welcome, {self.current_user}",
            font=("Arial", 14, "bold")
        ).pack(pady=15)

        tk.Button(
            self.root,
            text="Wählen Sie die Word welche in Pdf kovertieren wollen",
            width=45,
            command=self.choose_file
        ).pack(pady=5)

        tk.Button(
            self.root,
            text="Logout",
            width=45,
            command=self.logout
        ).pack(pady=5)

        tk.Button(
            self.root,
            text="Exit",
            width=45,
            command=self.root.quit
        ).pack(pady=5)

    def choose_file(self):
        file_path = filedialog.askopenfilename(
            title="Wählen Sie Word Datei",
            filetypes=[("Word files", "*.doc *.docx *.odt")]
        )
        if file_path:
            word_to_pdf(file_path)

    def logout(self):
        self.current_user = None
        self.show_login()


#  START
if __name__ == "__main__":
    root = tk.Tk()
    app = App(root)
    root.mainloop()
