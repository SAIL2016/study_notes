

4.闰年的判断方法：能被4整除，但不能被100整除；能被400整除；

5.补零：%03d

7.谨记输出格式，两数之间注意有无空格

9.前缀和s[i]=s[i-1]+a[i]

差分数组适用于区间的加减，前缀和可以还原成原数组

A[left]++，A[right+1]--





# 常用输入输出

```c++
#include<iostream>
#include<sstream>
#include<vector>
#include<algorithm>
using namespace std;
int main(){
string s;
    while (cin >> s)
    {
        stringstream ss;
        ss << s;

        vector<string> words;
        string word;
        while (getline(ss, word, ','))
        {
            words.push_back(word);
        }

        sort(words.begin(), words.end());
        for (int i = 0; i < (int)words.size() - 1; i ++)
             cout << words[i] << ',';
         cout << words.back() << endl;
    }
    return 0;
}
```



# STL

Set使用方法：insert()插入元素

find或count可用来判断是否存在某元素

```c++
begin()	//返回set容器的第一个迭代器
end()	//返回set容器的最后一个迭代器后面的一个位置
clear()	//删除set容器中的所有元素
empty() //判断set容器是否为空
max_size()//返回set容器可能包含的元素最大个数
size()	//返回当前set容器中的元素个数
rbegin()//返回的值和end()相同
rend()	//返回的值和begin()相同

//容器遍历
for(it=s.begin();it!=s.end();++it)
//++it比it++效率高
```





# 滑动窗口

```c++
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        if(s.size() == 0) return 0;
        unordered_set<char> lookup;
        int maxStr = 0;
        int left = 0;
        for(int i = 0; i < s.size(); i++){
            while (lookup.find(s[i]) != lookup.end()){
                lookup.erase(s[left]);
                left ++;
            }
            maxStr = max(maxStr,i-left+1);
            lookup.insert(s[i]);
    }
        return maxStr;
    }
};
```





## 







# 取整

```c++
//头文件
# include<math.h>
// 或
# inculde<cmath>

floor() //向下取整
ceil()  //向上取整
round() //四舍五入
fix()   //朝零方向取整
```





# 优先队列（堆）

[priority_queue](https://blog.csdn.net/weixin_36888577/article/details/79937886)

既然是队列那么先要包含头文件#include\<queue\>, 他和queue不同的就在于我们可以自定义其中数据的优先级, 让优先级高的排在队列前面，优先出队。

优先队列具有队列的所有特性，包括基本操作，只是在这基础上添加了内部的一个排序，它本质是一个堆实现的，和队列基本操作相同：

- top 访问队头元素
- empty 队列是否为空
- size 返回队列内元素个数
- push 插入元素到队尾 (并排序)
- emplace 原地构造一个元素并插入队列
- pop 弹出队头元素
- swap 交换内容

定义：priority_queue<Type, Container, Functional>

Type 就是数据类型，Container 就是容器类型（Container必须是用数组实现的容器，比如vector,deque等等，但不能用 list。STL里面默认用的是vector），Functional 就是比较的方式，当需要用自定义的数据类型时才需要传入这三个参数，使用基本数据类型时，只需要传入数据类型，默认是大顶堆

```c++
//升序队列
priority_queue <int,vector<int>,greater<int> > q;
//降序队列
priority_queue <int,vector<int>,less<int> >q;
//greater和less是std实现的两个仿函数（就是使一个类的使用看上去像一个函数。其实现就是类中实现一个operator()，这个类就有了类似函数的行为，就是一个仿函数类了）

priority_queue<int> a;  //等同于 priority_queue<int,vector<int>,less<int>> a;
priority_queue<int,vector<int>,greater<int>> c; //这样就是小顶堆
priority_queue<pair<int, int>> a;  //先比较第一个元素，相等再比较第二个


//对于自定义类型：
// 方法1
struct tmp1 //运算符重载<
{
    int x;
    tmp1(int a) {x = a;}
    bool operator<(const tmp1& a) const
    {
        return x < a.x; //大顶堆
    }
};
priority_queue<tmp1> d;

// 方法2
struct tmp2 //重写仿函数
{
  bool operator() (tmp1 a, tmp1 b) 
  {
      return a.x < b.x; //大顶堆
  }
};
priority_queue<tmp1, vector<tmp1>, tmp2> f;
```







# 字符串

## 常见问题

LIS（最长递增子序列）、LCS（最长公共子序列、最长公共子串）、LCP（最长公共前缀）、LPS（最长回文子序列、最长回文子串）、ED（最小编辑距离，也叫 “Levenshtein 距离”）、 KMP（一种字符串匹配的高效算法）。

LIS（Longest Increasing Subsequence，不要求连续）：

dp[i] = max(dp[j])+1 0<=j<i且nums[j]<nums[i]，dp[i]初始化为1

LCIS（Longest Continuous Increasing Subsequence，要求连续的LIS）：

dp[i] = dp[i-1]+1 nums[i-1]<nums[i],dp[i]初始化为1

LCS(Longest Common Subsequence):





## KMP

最关键的是计算出next数组，计算next数组与匹配模式串的操作有类似之处

```c++
class Solution {
public:
    int strStr(string haystack, string needle) {
        int n = haystack.size(), m = needle.size();
        vector<int> next(m,0);
        for (int i=1,j=0; i < m; i++)
        {
            while(j>0 && needle[j]!=needle[i])
            {
                j = next[j-1];    
            }
                
            if(needle[j] == needle[i])
            {
                j++;
            }
            
            next[i] = j;
        }

        for(int i=0,j=0;i<=n;i++)
        {
            while(j>0 && haystack[i]!=needle[j])
            {
                // printf("%d\n",j);
                j = next[j-1];
            }
                
            if(haystack[i] == needle[j])
            {
                j++;
            }
            // printf("%d %d\n",i,j);
            if(j==m) return i-j+1;
        }
        return -1;
    }
};
```







# 数学

## 求最大公因数：

gcd(a,b) = gcd(b,a mod b)

两数的公因数是最大公因数的因数

## 取模运算性质

```c++
(a + b) % p = (a % p + b % p) % p （1）
(a - b) % p = (a % p - b % p) % p （2）
(a * b) % p = (a % p * b % p) % p （3）
```

## 快速幂

角度1：将指数转化为二进制形式，把为1的位置p对应的x^p^乘起来。

角度2：指数为偶数把底数的二分之一指数次方乘起来，否则底数二分之一次方（取整）相乘再多乘一个底数。

![image-20231023143605927](assets/image-20231023143605927.png)



```c++
long long fastPower(long long base, long long power) {
    long long result = 1;
    while (power > 0) {
        if (power % 2 == 0) {
            //如果指数为偶数
            power = power / 2;//把指数缩小为一半
            base = base * base % 1000;//底数变大成原来的平方
        } 
        else {
            //如果指数为奇数
            power = power - 1;//把指数减去1，使其变成一个偶数
            result = result * base % 1000;//此时记得要把指数为奇数时分离出来的底数的一次方收集好
            power = power / 2;//此时指数为偶数，可以继续执行操作
            base = base * base % 1000;
        }
    }
    return result;
 }

//终极优化
long long fastPower(long long base, long long power) {
     
    while (power > 0) {
        if (power & 1) {//此处等价于if(power%2==1)
            result = result * base % 1000;
        }
        power >>= 1;//此处等价于power=power/2
        base = (base * base) % 1000;
    }
    return result;
}

```

## 矩阵快速幂

把快速幂的result = 1变成单位矩阵，把乘法变为矩阵乘法。



