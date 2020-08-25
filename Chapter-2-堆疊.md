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

## ２. 堆疊應用