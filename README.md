# calculator-CLI-App
# calculator.py

print("=== Simple Calculator ===")
print("Available operations: add, sub, mul, div")
print("Type 'exit' to quit.\n")

while True:
    user_input = input("Enter operation (e.g., add 4 5): ")

    if user_input.lower() == "exit":
        print("Goodbye!")
        break

    parts = user_input.split()
    if len(parts) != 3:
        print("Invalid input. Use: <operation> <num1> <num2>")
        continue

    op, a, b = parts

    try:
        a = float(a)
        b = float(b)
    except ValueError:
        print("Please enter valid numbers.")
        continue

    if op == "add":
        result = a + b
    elif op == "sub":
        result = a - b
    elif op == "mul":
        result = a * b
    elif op == "div":
        if b == 0:
            print("Error: Cannot divide by zero.")
            continue
        result = a / b
    else:
        print("Unknown operation.")
        continue

    print("Result:", result, "\n")
