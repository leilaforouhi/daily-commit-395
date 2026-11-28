import re
from collections import Counter
from pathlib import Path

def analyze_logs(filename):
    path = Path(filename)

    if not path.is_file():
        print("Log file not found.")
        return

    status_codes = Counter()
    endpoints = Counter()
    total_requests = 0

    pattern = re.compile(
        r'"(?:GET|POST|PUT|DELETE|PATCH) '
        r'([^ ]+) HTTP/[^"]+" (\d{3})'
    )

    try:
        with path.open("r", encoding="utf-8") as file:
            for line in file:
                match = pattern.search(line)

                if not match:
                    continue

                endpoint = match.group(1)
                status = match.group(2)

                total_requests += 1
                status_codes[status] += 1
                endpoints[endpoint] += 1

    except OSError as error:
        print(f"Error reading file: {error}")
        return

    print("\n--- Server Log Report ---")
    print(f"Total requests: {total_requests}")

    print("\nStatus codes:")

    for code, count in sorted(status_codes.items()):
        print(f"{code}: {count}")

    print("\nMost requested endpoints:")

    for endpoint, count in endpoints.most_common(5):
        print(f"{endpoint}: {count}")

    errors = sum(
        count for code, count in status_codes.items()
        if code.startswith(("4", "5"))
    )

    print(f"\nTotal failed requests: {errors}")

    success = status_codes.get("200", 0)
    print(f"Successful requests (200): {success}")

def main():
    filename = input("Enter server log file: ").strip()
    analyze_logs(filename)

if __name__ == "__main__":
    main()
