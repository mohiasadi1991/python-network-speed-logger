import csv
import time
import urllib.request
from datetime import datetime
from pathlib import Path

LOG_FILE = Path("speed_history.csv")

TEST_URL = "https://speed.cloudflare.com/__down?bytes=5000000"
UPLOAD_URL = "https://speed.cloudflare.com/__up"

def download_speed():
    start = time.time()

    with urllib.request.urlopen(TEST_URL, timeout=30) as response:
        data = response.read()

    elapsed = time.time() - start
    mbps = (len(data) * 8) / (elapsed * 1_000_000)

    return round(mbps, 2)

def upload_speed():
    data = b"0" * 1_000_000
    request = urllib.request.Request(
        UPLOAD_URL,
        data=data,
        headers={"Content-Type": "application/octet-stream"},
        method="POST"
    )

    start = time.time()

    with urllib.request.urlopen(request, timeout=30) as response:
        response.read()

    elapsed = time.time() - start
    mbps = (len(data) * 8) / (elapsed * 1_000_000)

    return round(mbps, 2)

def save_result(download, upload):
    file_exists = LOG_FILE.exists()

    with LOG_FILE.open("a", newline="", encoding="utf-8") as file:
        writer = csv.writer(file)

        if not file_exists:
            writer.writerow([
                "Date", "Download Mbps", "Upload Mbps"
            ])

        writer.writerow([
            datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            download,
            upload
        ])

def show_history():
    if not LOG_FILE.exists():
        print("No speed history available.")
        return

    with LOG_FILE.open("r", encoding="utf-8") as file:
        for row in csv.reader(file):
            print(" | ".join(row))

def main():
    while True:
        print("\n===== NETWORK SPEED LOGGER =====")
        print("1. Run speed test")
        print("2. View history")
        print("3. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            try:
                print("\nTesting download speed...")
                download = download_speed()

                print("Testing upload speed...")
                upload = upload_speed()

                print("\n===== RESULTS =====")
                print(f"Download: {download} Mbps")
                print(f"Upload:   {upload} Mbps")

                save_result(download, upload)
                print("Result saved successfully!")

            except Exception as error:
                print(f"Speed test failed: {error}")

        elif choice == "2":
            show_history()

        elif choice == "3":
            print("Goodbye!")
            break

        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
