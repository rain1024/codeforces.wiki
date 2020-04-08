Sử dụng scanf và cin đối với các bài toán yêu cầu đọc nhiều dữ liệu (10^5) có thể đưa đến sự khác biệt rất lớn. 

Kết quả giữa 2 submission trong problem [227B](http://codeforces.com/contest/227/problem/B)

| Submission | Time  |
|------------|-------|
| 75798770   | 92 ms |
| 75798824   | 624ms |


Sự khác biệt duy nhất là sử dụng scanf và cin

Submission [#75798770](http://codeforces.com/contest/227/submission/75798770) - sử dụng scanf

```
#include <iostream>
#include <map>
 
#define ll long long
using namespace std;
int n, m, x, a[100005];
 
int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; i++) {
        scanf("%d", &x);
        a[x] = i;
    }
    cin >> m;
    ll s1 = 0, s2 = 0;
    while (m--) {
        scanf("%d", &x);
        s1 += a[x];
        s2 += n - a[x] + 1;
    }
    cout << s1 << " " << s2;
}
```

Submission [#75798824](http://codeforces.com/contest/227/submission/75798824) - sử dụng cin

```
#include <iostream>
#include <map>
 
#define ll long long
using namespace std;
int n, m, x, a[100005];
 
int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; i++) {
        cin >> x;
        a[x] = i;
    }
    cin >> m;
    ll s1 = 0, s2 = 0;
    while (m--) {
        cin >> x;
        s1 += a[x];
        s2 += n - a[x] + 1;
    }
    cout << s1 << " " << s2;
}
```