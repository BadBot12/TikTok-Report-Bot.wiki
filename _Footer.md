import tkinter as tk
from tkinter import ttk, messagebox
import requests
import threading
import time

class TikTokReportBot:
    def __init__(self, root):
        self.root = root
        self.root.title("TikTok Report Bot - BadBot")
        self.root.geometry("500x600")
        self.root.resizable(False, False)
        
        # Report reasons
        self.reasons = {
            "1": "Report content",
            "2": "Spam or harassment", 
            "3": "Under 13 years of age",
            "4": "Fake information pseudonym",
            "5": "Hate speech",
            "6": "Porn",
            "7": "Terrorist organizations",
            "8": "Self-harm",
            "9": "Harassment or bullying someone I know"
        }
        
        self.setup_ui()
        
    def setup_ui(self):
        # Title
        title_frame = tk.Frame(self.root, bg="#8400ff")
        title_frame.pack(fill="x", pady=(0, 10))
        
        title_label = tk.Label(title_frame, text="TikTok Report Bot", 
                              font=("Arial", 20, "bold"), fg="white", bg="#6200ff")
        title_label.pack(pady=15)
        
        # Input fields
        input_frame = tk.LabelFrame(self.root, text="Target Information", font=("Arial", 12, "bold"))
        input_frame.pack(fill="x", padx=20, pady=10)
        
        tk.Label(input_frame, text="TikTok Username/URL:").pack(anchor="w", padx=15, pady=5)
        self.target_entry = tk.Entry(input_frame, font=("Arial", 12), width=40)
        self.target_entry.pack(padx=15, pady=5)
        
        tk.Label(input_frame, text="Your TikTok Account:").pack(anchor="w", padx=15, pady=5)
        self.account_entry = tk.Entry(input_frame, font=("Arial", 12), width=40)
        self.account_entry.pack(padx=15, pady=5)
        
        # Report reasons buttons
        reasons_frame = tk.LabelFrame(self.root, text="Select Report Reason", font=("Arial", 12, "bold"))
        reasons_frame.pack(fill="x", padx=20, pady=10)
        
        self.selected_reason = tk.StringVar()
        for key, value in self.reasons.items():
            btn = tk.Radiobutton(reasons_frame, text=f"[{key}] {value}", 
                               variable=self.selected_reason, value=key,
                               font=("Arial", 10))
            btn.pack(anchor="w", padx=15, pady=3)
        
        # Control buttons
        btn_frame = tk.Frame(self.root)
        btn_frame.pack(pady=20)
        
        self.start_btn = tk.Button(btn_frame, text="🚀 START MASS REPORT", 
                                  font=("Arial", 14, "bold"), bg="#2f00ff", fg="white",
                                  width=20, height=2, command=self.start_reporting)
        self.start_btn.pack(side="left", padx=10)
        
        self.stop_btn = tk.Button(btn_frame, text="⏹️ STOP", 
                                 font=("Arial", 14, "bold"), bg="#4744ff", fg="white",
                                 width=15, height=2, command=self.stop_reporting,
                                 state="disabled")
        self.stop_btn.pack(side="left", padx=10)
        
        # Status and log
        self.status_label = tk.Label(self.root, text="Status: Ready", 
                                   font=("Arial", 12, "bold"), fg="#2500aa")
        self.status_label.pack(pady=10)
        
        log_frame = tk.LabelFrame(self.root, text="Activity Log", font=("Arial", 12, "bold"))
        log_frame.pack(fill="both", expand=True, padx=20, pady=10)
        
        self.log_text = tk.Text(log_frame, height=10, font=("Arial", 10))
        scrollbar = tk.Scrollbar(log_frame, orient="vertical", command=self.log_text.yview)
        self.log_text.configure(yscrollcommand=scrollbar.set)
        
        self.log_text.pack(side="left", fill="both", expand=True, padx=10, pady=10)
        scrollbar.pack(side="right", fill="y", pady=10)
        
        self.reporting = False
        self.report_count = 0
        
    def log(self, message):
        timestamp = time.strftime("%H:%M:%S")
        self.log_text.insert(tk.END, f"[{timestamp}] {message}\n")
        self.log_text.see(tk.END)
        self.root.update()
        
    def start_reporting(self):
        target = self.target_entry.get().strip()
        account = self.account_entry.get().strip()
        reason = self.selected_reason.get()
        
        if not all([target, account, reason]):
            messagebox.showerror("Error", "Please fill all fields and select a reason!")
            return
            
        self.reporting = True
        self.start_btn.config(state="disabled")
        self.stop_btn.config(state="normal")
        self.status_label.config(text="Status: REPORTING...", fg="#6200ff")
        
        # Start reporting in separate thread
        thread = threading.Thread(target=self.report_loop, args=(target, account, reason))
        thread.daemon = True
        thread.start()
        
    def stop_reporting(self):
        self.reporting = False
        self.start_btn.config(state="normal")
        self.stop_btn.config(state="disabled")
        self.status_label.config(text="Status: Stopped", fg="#6044ff")
        self.log("Reporting stopped by user.")
        
    def simulate_report(self, target, account, reason):
        """Simulate TikTok report request"""
        try:
            # This is a simulation - replace with actual TikTok API/report endpoint
            headers = {
                'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
                'Content-Type': 'application/json',
            }
            
            # Simulated payload structure
            payload = {
                "target": target,
                "reason": self.reasons[reason],
                "account": account,
                "report_type": reason
            }
            
            # In real implementation, you'd send to TikTok's report endpoint
            # response = requests.post("https://www.tiktok.com/report", json=payload, headers=headers)
            
            time.sleep(2)  # Simulate network delay
            return True
            
        except Exception as e:
            self.log(f"Report failed: {str(e)}")
            return False
    
    def report_loop(self, target, account, reason):
        self.log(f"Starting mass report on: {target}")
        self.log(f"Reason: {self.reasons[reason]}")
        
        while self.reporting:
            success = self.simulate_report(target, account, reason)
            self.report_count += 1
            
            if success:
                self.log(f"✅ Report #{self.report_count} sent successfully!")
                self.status_label.config(text=f"Status: Active ({self.report_count} reports)", fg="#00aa00")
            else:
                self.log(f"❌ Report #{self.report_count} failed!")
            
            if not self.reporting:
                break
                
            time.sleep(3)  # Delay between reports
        
        self.log(f"Total reports sent: {self.report_count}")

def main():
    root = tk.Tk()
    app = TikTokReportBot(root)
    root.mainloop()

if __name__ == "__main__":
    main()