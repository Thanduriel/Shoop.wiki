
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
			void SetData(int _someData);
			int GetData() const { return m_someData; }
			float PublicMethod();
		private:
			int m_someData;
			bool PrivateMethod();
		};

		enum Thing
		{
			OneThing,
			AnotherThing,
		}
	}