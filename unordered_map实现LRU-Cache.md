### unordered_map模拟操作系统页面缓存LRU算法
_**设计思路**_

学习操作系统的时候，我们直到一个内存置换的算法：LRU（Least Recently Used）。常用缓存的设计思路是一致的，每次查询(或者输入)一个新的数据的时候，若该数据不在缓存中，那么需要将缓存中“最不常用”的数据删掉，并将该数据放置在缓存的起始位置（意思就是最快能取到的地方），因为我们有假设：当前我们用的数据很有可能在未来频繁的用到。

***
_**结构实现**_

上述讲了大致的cache设计思路，根据思路我们可以直接想到缓存中必须有一个标志变量来表示的缓存的容量：m_capacity。

而最终我们选择使用链表来存储所有的缓存数据(以下假设数据是string),并用一个map来保存每个数据以及其在链表中的位置。利用map我们可以每次快速判断新来的数据是否在缓存中。

具体如下：

    list<string> m_list;//链表来保存实际数据

    typedef unordered_map<string, list<string>::iterator> Map_t;

    Map_t map_t;//保存每个数据在链表中的位置

    int m_capacity;//表示链表的最大容量

每次查询一个数据时，我们先判断是否在链表中，若在链表中，我们需要将其移动到链表的首部(或者尾部)

具体如下：

    string get(string key)
    {
        Map_t::iterator iter = map_t.find(key);//查询

        if(iter == map_t.end()) return "";//没有返回空

        map_t[key] = promote(iter->second);//有的话移动元素到队尾

        return *map_t[key];
    }

    list<string>::iterator promote(list<string>::iterator iter)
    {
        list<string>::iterator newIter=m_list.insert(m_list.end(),*iter);//在队尾插入元素
    
        m_list.erase(iter);//删除原位置的元素

        return newIter;//返回新位置
    }

要将新的数据插入到缓存中时：

我们先判断是否存在链表中，若有，则直接将其设置到队尾
若没有我们要判断当前链表的大小 
若小于m_capacity，那么直接插入到链表的队尾
若大于等于m_capacity，那么需要将链表中队头元素删掉，然后在队尾插入新的元素

具体实现如下：

    void set(string key)
    {
        Map_t::iterator iter = map_t.find(key);
    
        if(iter != map_t.end()) 
        {
            map_t[key] = promote(iter->second);//设置到队头
        }
        else
       {
            if(m_list.size() < m_capacity)
            {
                map_t[key] = m_list.insert(m_list.end(),key); //插入到队头
            }else{
                //先删除队头元素
                map_t.erase(m_list.front());
                m_list.pop_front();

                //插入新的到队尾
                map_t[key] = m_list.insert(m_list.end(),key); 
            }
        }

    }
 
上述几个操作基本可以表示出我们常用的cache缓存，实际设计中单链表可能还会换成双向链表等….