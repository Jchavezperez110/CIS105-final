# CIS105-final
# Keystone Coffee Supply - Order Tracker

## What the Program Does
This program tracks daily customer orders and inventory levels for Keystone Coffee Supply. It calculates individual order totals (including loyalty member discounts and 6% PA sales tax), computes the daily grand total and average order amount, prints shipping receipts, flags low-stock inventory items that need to be reordered, and searches customer orders by name.

## How to Run It
1. Make sure Python 3 is installed on your computer.
2. Open a terminal in the project folder (`CIS105-final`).
3. Run the script with:
   ```bash
   python3 order_tracker.py

## Bugs I Found and Fixed

1. Loyalty discount was added instead of subtracted: In the order total calculation, loyalty members were being charged an extra 10% (subtotal + subtotal * DISCOUNT) instead of receiving a 10% discount. I changed the + to - so members save 10%.
2. Average order divided by the wrong number: The average order calculation used len(orders) - 1, which divided the grand total by 3 orders instead of 4. I changed it to len(orders) so all orders are included.
3. KeyError crash in receipts ('adress' typo): When printing shipping addresses, the code tried to access o["adress"], which crashed the program because the dictionary key is spelled "address". I fixed the spelling to "address".
4. Low-stock loop skipped the last inventory item: The inventory loop used range(len(inventory) - 1), which stopped before checking the final item (French Press, which only had 3 in stock). I updated the loop to iterate through every item in inventory so low-stock items are properly flagged for reorder.


## What I Changed

1. Refactored pricing math into a function: Moved the subtotal, loyalty discount, and sales tax logic into a reusable calculate_order_total(order) function so the daily totals loop is cleaner and easier to maintain.
2. Improved variable readability: Renamed short, unclear loop variables like o and i to descriptive names (order and item).
3. Added customer order search: Created find_orders(customer) to perform a case-insensitive search for full or partial customer names and return a list of matching order dictionaries, along with example searches at the bottom of the script.
