# 17
code1
f = open("27-B.txt")
n = int(f.readline())
lefts = [0 for i in range(10)]
rights = [0 for i in range(10)]
for i in range(10):
    lefts[i] = 0
    rights[i] = 0
count = 0
sum = 0
for i in range(1, n + 1):
    num = int(f.readline())
    sum = sum + num
    if num % 2 == 0:
        count = count + 1
    d = count % 10
    if lefts[d] == 0:
        lefts[d] = sum
    rights[d] = sum
maxsum = 0
if count % 10 == 0:
    print(sum)
else:
    for i in range(1, count % 10 + 1):
        if (rights[i] - lefts[i]) > maxsum:
            maxsum = rights[i] - lefts[i]
if rights[0] > maxsum:
    maxsum = rights[0]
print(maxsum)
