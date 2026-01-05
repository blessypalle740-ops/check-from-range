# check-from-range
def check(num):
    if (num%2==0 and num%7==0):
        print("PrepInsta")
    elif(num%2==0 and num%7!=0):
        print("Prep")
    elif(num%2!=0 and num%7==0):
        print("Insta")
    else:
        print("Prepster")
        
n=int(input())
check(n)
