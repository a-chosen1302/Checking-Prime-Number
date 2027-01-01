# Checking-Prime-Number
# C++ 


#include <iostream>
using namespace std;

bool isPrime(int n) {
  if (n <= 1) {
    return false;
  }
  if (n <= 3) {
    return true;
  }
  if (n % 2 == 0 || n % 3 == 0) {
    return false;
  }

  for (long long d = 5; d * d <= n; d += 6) {
    if (n % d == 0 || n % (d + 2) == 0) {
      return false;
    }
  }
  return true;
}

int main() {
  int n;
  if (cin >> n) {
    cout << (isPrime(n) ? "true" : "false") << endl;
  } else {
      cout << "Enter only numbers" << endl;
  }
  return 0;
}
