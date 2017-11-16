
	namespace Name
	{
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
			float PublicMethod();
		private:
			int m_data;
			bool PrivateMethod();
		};

		enum Thing
		{
			OneThing,
			AnotherThing,
		}
	}