### 问题描述
- **LRUCache(int capacity) 以正整数作为容量 capacity 初始化 LRU 缓存**  
- **int get(int key) 如果关键字 key 存在于缓存中，则返回关键字的值，否则返回 -1**   
- **`void put(int key, int value)` 如果关键字已经存在，则变更其数据值；如果关键字不存在，则插入该组「关键字-值」。当缓存容量达到上限时，它应该在写入新数据之前删除最久未使用的数据值，从而为新的数据值留出空间。**  
- **在 `O(1)` 时间复杂度内完成这两种操作**  

### 数据结构
- **使用双向链表（STL list）储存缓存内容 (使用 STL `pair` {key, value} 表示)**  
- **使用哈希表 (STL unordered_map) 储存 “key” 到 “pair iterator” 的关系映射**  

### 流程图  
**get操作**
![[Pasted image 20250220152819.png]]  

**put操作**  
![[Pasted image 20250220152857.png]]
```c++
	typedef std::unordered_map<int, std::list<std::pair<int, int> >::iterator > CacheMap;
	typedef std::list<std::pair<int, int> > LRUList;

	class LRUCache {
		int _capacity;//想分配给list的容量，实际上是无限制，但当超过这个值时会触发额外的操作
		    LRUList _LRUList; //list，真正存储东西的地方，里面存的是一个pair,为什么存pair
							  //而不是只存值？因为删除时要根据key把map里的索引也删掉。
	    CacheMap _cacheMap;//一个<key,list迭代器>索引，用于快速找到在list中的迭代器
						//这里面的key和list中对应pair的key相同
	public:
	    LRUCache(int capacity) {
	        _capacity = capacity;
	    }

	    int get(int key) {
	        CacheMap::iterator cache_itr = _cacheMap.find(key);
	        if (cache_itr == _cacheMap.end() ) { 
	            return -1; 
	        }
	        makeMostRecent(key, _cacheMap[key]->second);
	        LRUList::iterator list_itr = _LRUList.end();
	        --list_itr;
	        return list_itr->second;
	    }

	    void put(int key, int value) {
	        if (_cacheMap.find(key) != _cacheMap.end()) {
	            makeMostRecent(key, value);
	            return;
	        }
	        if (_LRUList.size() >= _capacity) {
	            removeLeastRecentTask(key);
	        }
	        addMostRecentTask(key, value);
	    }

	private:
	    void makeMostRecent(int key, int value) {
	        _LRUList.erase(_cacheMap[key]);
	        _LRUList.push_back(std::make_pair(key, value) );
	        LRUList::iterator list_itr = _LRUList.end();
	        _cacheMap[key] = --list_itr;
	    }

	    void removeLeastRecentTask(int key) {
	        int keyToRemove = _LRUList.begin()->first;
	        _LRUList.erase(_LRUList.begin());
	        _cacheMap.erase(keyToRemove);
	    }

	    void addMostRecentTask(int key, int value) {
	        _LRUList.push_back(std::make_pair(key, value) );
	        LRUList::iterator list_itr = _LRUList.end();
	        _cacheMap[key] = --list_itr;
	    }
};
```