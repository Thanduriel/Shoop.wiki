
	namespace Name{
	
		template<typename T>
		struct Vec
		{
			T x,y;
		};
	
		class SomeClass
		{
		public:
			void SetData(int _data);
			int GetData() const { return m_data; }
		private:
			int m_data;
		};

	}