# 57.-Find-the-product-of-a-set-of-real-numbers
count = int(input("Enter the number of real numbers: "))

product = 1

for i in range(count):
    x = float(input("Enter a real number: "))
    product = product * x

print("The product of the numbers is:", product)
