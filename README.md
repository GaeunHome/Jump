# 數字跳躍

[![C](https://img.shields.io/badge/C-Language-A8B9CC)](https://en.wikipedia.org/wiki/C_(programming_language))

## 題目描述

考慮整數數線上的一隻蚱蜢，從數字x的地方往數字y的地方跳躍（數字x小於數字y）。

一開始蚱蜢每次跳躍的距離為L，當它發現下次跳躍會超過y時，也就是目前的位置P，再跳一次的位置P + L會大於y (P + L > y)時，蚱蜢會由位置P轉身往x的方向跳回去，此時蚱蜢每次往回跳的距離仍然是L。當蚱蜢跳回起點x時，它就會停下來。

請根據輸入的三個正整數x, y, L，將蚱蜢經過的地方全部印出來，其中一個數字輸出一行。

## 解題提示

若在目前的位置P再往前跳一次會超過y，表示P + L > y，也就是當 P + L <= y 時，要繼續往前跳。同理，在往回跳的過程中，若是目前的位置Q還沒回到起點x，則要繼續往回跳，也就是Q > x時，要繼續往回跳。

## 範例

### 輸入範例 1

```text
1 13 4
```

### 輸出範例 1

```text
1
5
9
13
9
5
1
```

### 輸入範例 2

```text
1 5 2
```

### 輸出範例 2

```text
1
3
5
3
1
```

## 解題思路

1. 讀入 x、y、L（程式裡是 `l`）。以 `m` 記錄目前的位置，從 x 開始並先印出 x；`f` 記錄最近一次跳到的位置；`flag` 記錄方向，`true` 是往 y 跳，`false` 是往 x 跳回去。
2. 往前跳時（`flag` 為 `true`），若 `m+l<=y` 就往前跳一次並印出位置；否則下一跳會超過 y，把 `flag` 改成 `false`，轉身往回跳。
3. 往回跳時（`flag` 為 `false`），若 `m-l>=x` 就往回跳一次並印出位置。
4. 跳回起點 x（`f == x`）時停止。若 y - x 小於 L（`(y-x)<l`），一開始就跳不出去，直接結束，只印出 x。

## 程式碼範例

```c
#include <stdlib.h>
#include <stdio.h>
#include <stdbool.h>
  
int main() {
    int x, y, l;
    scanf("%d%d%d", &x, &y, &l);
    int m = x, f = x + l; // f：最近一次跳到的位置，先給不等於 x 的初值，迴圈才會開始
    bool flag=true; //方向
    printf("%d\n", m);
    while(f!=x) {
      if( f==x || (y-x)<l) {
        break;
      }
      if(flag==true) {
        if(m+l<=y) {
            m+=l;
            f=m;
            printf("%d\n", f);
        }
        else {
          flag=false;
        }
      }
      else {
        if(m-l>=x) {
            m-=l;
            f=m;
            printf("%d\n", f);
          }
      }
    }
}
```

## 專案結構

```
Jump/
├── src/
│   └── jump.c          # 主程式
├── .gitignore
└── README.md
```

## 編譯與執行

```bash
mkdir -p build
gcc -o build/jump src/jump.c
./build/jump
```
