# 2.13-Error-Exception-Handling
1. Safe Playlist Division (safe_playlist_divide)
Catch ZeroDivisionError when num_playlists is 0, print 'Cannot divide by zero playlists!', and return None (or 0 if you prefer a numeric fallback):

Python
def safe_playlist_divide(total_songs, num_playlists):
    try:
        return total_songs / num_playlists
    except ZeroDivisionError:
        print("Cannot divide by zero playlists!")
        return None


print(safe_playlist_divide(120, 4))  # 30.0
print(safe_playlist_divide(120, 0))  # Cannot divide by zero playlists! -> None
2. Zomato-Style Bill Splitter with try / except / else / finally
Use try for parsing and division, except for invalid types (ValueError) or zero friends (ZeroDivisionError), else to display the share only when no exception occurred, and finally so the closing message always prints:

Python
def split_zomato_bill():
    try:
        bill_amount = float(input("Enter total bill amount: "))
        num_friends = int(input("Enter number of friends: "))
        if num_friends <= 0:
            raise ZeroDivisionError("Number of friends must be at least 1.")
        share = bill_amount / num_friends
    except ValueError:
        print("Invalid input! Please enter numeric values for bill amount and friends.")
    except ZeroDivisionError:
        print("Cannot split a bill among 0 or fewer friends!")
    else:
        print(f"Each person pays: ₹{share:.2f}")
    finally:
        print("Thank you for using Bill Splitter!")


# split_zomato_bill()
3. Custom Exception InvalidDiscountError in get_discounted_price
Subclass Exception to define InvalidDiscountError, raise it when discount_percent is outside 0 to 100 (inclusive), and catch it when calling the function:

Python
class InvalidDiscountError(Exception):
    """Raised when a discount percentage is outside the valid 0-100 range."""


def get_discounted_price(price, discount_percent):
    if not (0 <= discount_percent <= 100):
        raise InvalidDiscountError("Discount percentage must be between 0 and 100.")
    return price * (1 - discount_percent / 100)


for sample_price, sample_discount in [(1000, 15), (1000, 120), (500, -5)]:
    try:
        final_price = get_discounted_price(sample_price, sample_discount)
        print(f"Discounted price: {final_price}")
    except InvalidDiscountError:
        print("Discount must be between 0 and 100%")
4. Debug Non-Integer Input for Instagram followers
Wrap int(followers) inside a try block and catch ValueError so non-integer entries like "abc" or "1.2k" print 'Invalid input!' instead of crashing with a traceback:

Python
followers = input("Enter your Instagram followers: ")

try:
    follower_count = int(followers)
    print("You have", follower_count, "followers")
except ValueError:
    print("Invalid input!")

1. Per-Record try/except with logging
Use logging instead of bare print() so warnings/errors include timestamps or levels and can be routed to the console or a log file later:

Python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(levelname)s | %(message)s",
)


def parse_user_record(record):
    """Validate and normalize a single user record dict."""
    if not isinstance(record, dict):
        raise TypeError(f"Expected dict, got {type(record).__name__}")

    username = record.get("username")
    if not isinstance(username, str) or not username.strip():
        raise ValueError("Missing or empty 'username'")

    raw_age = record.get("age")
    try:
        age = int(raw_age)
    except (TypeError, ValueError) as exc:
        raise ValueError(f"Invalid age {raw_age!r} for {username!r}") from exc

    if not (0 <= age <= 120):
        raise ValueError(f"Out-of-range age {age} for {username!r}")

    return {
        "username": username.strip().lower(),
        "age": age,
    }


def process_users(records):
    valid_users = []
    rejected_count = 0

    for idx, record in enumerate(records):
        try:
            cleaned = parse_user_record(record)
        except (TypeError, ValueError) as exc:
            rejected_count += 1
            logging.warning("Skipping record at index %d: %s", idx, exc)
            continue

        valid_users.append(cleaned)

    logging.info(
        "Processed %d records: %d valid, %d skipped",
        len(records),
        len(valid_users),
        rejected_count,
    )
    return valid_users


raw_users = [
    {"username": "Aarav_S", "age": "22"},
    {"username": "", "age": 19},               # Invalid: missing username
    {"username": "Meera.K", "age": 25},
    {"username": "Kabir", "age": "not_a_num"}, # Invalid: non-numeric age
    {"username": "Diya_R", "age": 150},        # Invalid: age out of range
    {"username": "Rohan.V", "age": 30},
]

clean_users = process_users(raw_users)
print("Valid users:", clean_users)
2. Why This Pattern Works Well in Data Pipelines
Isolates failures: Wrapping only the per-item conversion/validation step means one malformed dictionary never aborts the rest of the batch.

Preserves context: Including the loop index (idx) and field details makes it easy to trace bad rows back to their source file or API payload.

Keeps outputs clean: Only verified records enter valid_users, while bad entries are surfaced in logs rather than silently corrupting downstream calculations.

3. Capturing Rejected Records for Inspection
If you want to inspect or export bad entries later (for example, to review dirty data in a notebook), collect them alongside valid_users:

Python
def process_users_with_errors(records):
    valid = []
    errors = []

    for idx, record in enumerate(records):
        try:
            valid.append(parse_user_record(record))
        except (TypeError, ValueError) as exc:
            errors.append({"index": idx, "record": record, "reason": str(exc)})

    return valid, errors
