## １. 堆疊: FILO，插入與刪除都在同一邊
### 關鍵Code
1. Insert
```c
int push(int a[], int d, int *top) //假設a陣列大小10，top預設-1，top可儲存Index:0~9
{
    if(top >= sizeof(a)/int - 1){ // 若top到9
       printf("Stack Full\n");
       return 0;
    }
    
    *top = *top + 1
    a[*top] = d
    return 1;
}
```
2. Pop
```c
int pop(int a[], int *top)
{
   int tmp;
   if(top < 0 ){ // 若top<0，Stack為空
       printf("Stack Empty\n");
       return 0;
    }
    
   tmp = a[top]
   *top = *top - 1;    
   return tmp;
}
```
--------------------
## ２. 佇列: LIFO，插入與刪除非同一邊
* [**全域變數**]()宣告 : 

### [**佇列Front與Rear的３種狀態關係，請看手寫筆記**，稍微複雜]()
1. [**Rear == Front**]() : 佇列為空(Empty)

2. [**Rear == Max - 1** : Front的２種狀態]()
    1. **Front == -1** : 佇列為全滿(Full)
    
    2. **Front != -1** : [Front以前的Index都尚有空位，**需要搬移**]()

3. [**Rear != Max - 1**]() : [Front不管指向哪裡，**Rear之後都還有空位，還可以向後增加**]()

```c
const int N = 100
int q[N];
int front, rear;
```
1. 初始化
```c
void CreatQ(){
   front = rear = -1;
}
```

2. 檢查是否空
```c
int IsQEmpty(){
  if front = rear{
    return 1
  }
  return -1
}
```

2. 檢查是否空滿
```c
int IsQFull(){
   if (rear == N-1) && (front == -1){
      return 1
   }
   return -1
}
```

3. 插入Enqueue
```c
int Enqueue(int d){
   if (IsFull == )
}
```

4. 刪除Dequeue
```c
```

5. 印出頭Q
```c
```

6. Queue向前移動
```c
```