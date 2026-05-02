print("Electronic Circuit Calculator")
print("1. Voltage")
print("2. Current")
print("3. Resistance")
print("4. Power")

choice = int(input("Enter choice: "))

if choice == 1:
    i = float(input("Enter Current: "))
    r = float(input("Enter Resistance: "))
    print("Voltage =", i * r)

elif choice == 2:
    v = float(input("Enter Voltage: "))
    r = float(input("Enter Resistance: "))
    print("Current =", v / r)

elif choice == 3:
    v = float(input("Enter Voltage: "))
    i = float(input("Enter Current: "))
    print("Resistance =", v / i)

elif choice == 4:
    v = float(input("Enter Voltage: "))
    i = float(input("Enter Current: "))
    print("Power =", v * i)

else:
    print("Invalid choice")
