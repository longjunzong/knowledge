**要求：无参构造（一个空字符串），有参构造（c风格字符串，二进制字符串），析构，移动、拷贝构造，移动、拷贝赋值运算符（自赋值检查），append函数（扩容）**  

**细节**  
- **涉及移动的需要在后面加noexcept**  
- **默认是一个空字符串**  
- **检查nullptr**  
- **对小字符串进行优化，即若初始化传入的字符串很小，我们设置一个最小的空间（15），使得即使字符串很小，我们也分配15字节的空间**  
- **手动在字符串最后添\0**  
- **实际分配空间大小为capacity+1，因为多了一个\0**  
- **拷贝时，应使用std::memcpy而不是std::strcpy，因为必须要支持c风格字符串，并且要把末尾的\0也拷贝过去**  

```c++
	class string {
	public :
		static const size_t s_min_capacity;
	private:
		char* data_;
		size_t size_; //不包括最后的\0
		size_t capacity_;  //不包括最后的\0

		void realloc_data(size_t new_cap) //用于给字符串扩容或缩小容量
		{
			new_cap=std::max(new_cap,s_min_capacity);
			char* new_data=new char[new_cap+1];
			if(size_>0)
			{
				std::memcpy(new_data,data_,size_);
			}
			new_data[size_]='\0';
			delete[] data_;
			data_=new_data;
			capacity=new_cap;
		}

	public:
		string():size_(0),capacity_(s_min_capacity)
		{
			data=new char[capacity_+1];
			data[0]='\0';
		}

		string(const char* str)
		{
			if(!str)
			{
				throw std::invalid_argument("null pointer");
			}
			size_=std::strlen(str);
			capacity=std:max(size_,s_min_capacity);
			data=new char[capacity_+1];
			std:memcpy(data_,str,size_+1);
		}

		string(const void* data, size_t len)
		{
			if(!data)
			{
				throw std::invalid_argument("null pointer");
			}
			size_=len;
			capacity=std:max(len,s_min_capacity);
			data=new char[capacity_+1];
			std:memcpy(data_,str,size_+1);
			data[len]='\0';
		}

		string(const string& other):size_(other.size_),capacity_(other.capacity_)
		{
			data_=new char[capacity_+1];
			std::memcpy(data_,other.data_,size_+1);
		}

		string(string&& other):data_(other.data_),size_(other.size_),
								capacity_(other.capacity_) noexcept
		{
			other.data_=nullptr;
			other.size_=0;
			other.capacity_=0;
		}

		~string()
		{
			delete[] data_;
			
		}

		string& operator=(const string& other)
		{
			if(this!=&other)
			{
				char* new_data=new char[other.capacity_+1];
				delete[] data_;
				std:memcpy(new_data,other.data_,other.size_+1);
				data_=new_data;
				size_=other.size_;
				capacity_=other.capacity_;
			}
			return *this;
		}

		string& operator=(string&& other)
		{
			if(this!=&other)
			{
				delete[] data_;
				data_=other.data_;
				size_=other.size_;
				capacity_=other.capacity_;
				other.data_=nullptr;
				other.size_=0;
				other.capacity_=0;
			}
			return *this;
		}

		void reserve(size_t new_cap)
		{
			if(new_cap>capacity_)
				realloc_data(new_cap);
		}

		void shrink_to_fit()
		{
			if(capacity_>size_)
				realloc_data(size_);
		}

		string& append(const char* str, size_t len)
		{
			if(!str) throw std::invalid_argument("null pointer");
			if(size_+len>capacity_) reserve((size_+len)*2);
			std::memcpy(data_+size_,str,len);
			size_+=len;
			data[size_]='\0';
			return *this;
		}

		string& append(const char* str)
		{
			if(!str) throw std::invalid_argument("null pointer");
			return append(str,std::strlen(str));
		}

		const char* c_str() const noexcept {return data_;}
		const char* data() const noexcept {return data_;}
		size_t size() const noexcept {return size_;}
		size_t capacity_() const noexcept {return capacity_;}
		bool empty() const noexcept {return size_==0;}
	}
	const size_t string::s_min_capacity=15;
```