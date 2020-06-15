
Calculate Total Owed	Unpaid Invoices for Last Month and Current Month + Unpaid Invoices Pre-Last Month - Unallocated Cash (or + -)	Total (for current month)
Processing	7b	Calculate Over Limit for Current Month	• If Total Owed > Credit Limit then Over Limit = Total -Credit Limit
• Else Over Limit = 0	Over Limit (for current month)
Processing	7c	Calculate Total for Current and Next Month	Current Month + Next Month activity	Total (for Current and Next Month)
Processing	7d	Calculate Over Limit for Current and Next Month	• If Total Owed > Credit Limit then Over Limit = Total -Credit Limit
• Else Over Limit = 0	Over Limit (for Current and Next Month)
Processing	7e	Calculate Total for Next and Following Month	Next Month + Following Month activity	Total (for Next and Following Month)
Processing	7f	Calculate Over Limit for Next and Following Month	• If Total Owed > Credit Limit then Over Limit = Total -Credit Limit
• Else Over Limit = 0	Over Limit (for Next and Following Month)
Processing	7g	Calculate Over Filter	Over Limit (for current month) + Over Limit (for next month) + Over Limit (for following month)