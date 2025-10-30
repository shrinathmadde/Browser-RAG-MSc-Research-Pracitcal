# Browser-RAG-MSc-Research-Pracitcal


Site RAG Chrome Extension
│
├─── Main App (App.tsx)
│    ├─── Header
│    │    ├─── Logo/Branding
│    │    ├─── Model Selector (dropdown to select LLM)
│    │    ├─── Settings Button
│    │    └─── New Chat Button (clears conversation)
│    │
│    ├─── Index Component (Current Page/Site Management)
│    │    ├─── Display Current URL
│    │    ├─── Show Last Indexed Timestamp
│    │    ├─── Index Page Button
│    │    │    └─── Scrapes current page only
│    │    │         ├─── Option: Clear existing documents
│    │    │         └─── Stores documents in vector store
│    │    └─── Index Site Button
│    │         └─── Crawls entire site
│    │              ├─── Option: Allow backward links (crawl entire site vs. page + children)
│    │              ├─── Option: Clear existing documents
│    │              └─── Stores documents in vector store
│    │
│    └─── View Switcher
│         ├─── Settings Form (when settings open)
│         │    ├─── API Keys Configuration
│         │    │    ├─── OpenAI API Key
│         │    │    ├─── Anthropic API Key
│         │    │    ├─── Google GenAI API Key
│         │    │    ├─── Together AI API Key
│         │    │    ├─── FireCrawl API Key
│         │    │    └─── Ollama Base URL
│         │    ├─── Vector Store Configuration
│         │    │    ├─── Supabase URL
│         │    │    └─── Supabase Private Key
│         │    ├─── Advanced Settings
│         │    │    ├─── Max Context Documents
│         │    │    ├─── Max Chunk Size
│         │    │    └─── Max Chunk Overlap
│         │    └─── Save Button
│         │
│         └─── Chat View (default view)
│              ├─── Query Mode Toggle
│              │    ├─── Page Mode (search current page only)
│              │    └─── Site Mode (search entire indexed site)
│              │
│              ├─── Retrieval Mode Toggle
│              │    ├─── Base Mode (single query retrieval)
│              │    └─── Multi Mode (multi-query retrieval with generated queries)
│              │
│              ├─── Context Stuff Toggle
│              │    ├─── Enabled: Scrapes page & includes full content in prompt
│              │    └─── Disabled: Uses vector store retrieval
│              │
│              └─── Chat Thread
│                   ├─── Message List (user & assistant messages)
│                   └─── Input Box (send messages)
│
├─── Core Functionality
│    │
│    ├─── Document Indexing System
│    │    ├─── Scrape Mode (single page)
│    │    │    ├─── Uses FireCrawl API
│    │    │    ├─── Generates unique document IDs
│    │    │    └─── Adds indexing timestamp
│    │    │
│    │    ├─── Crawl Mode (entire site)
│    │    │    ├─── Uses FireCrawl API with crawl mode
│    │    │    ├─── Optional: Allow backward links
│    │    │    ├─── Generates unique document IDs
│    │    │    └─── Adds indexing timestamp
│    │    │
│    │    ├─── Document Processing
│    │    │    ├─── Text Splitting (RecursiveCharacterTextSplitter)
│    │    │    ├─── Chunk size configuration
│    │    │    └─── Chunk overlap configuration
│    │    │
│    │    ├─── Vector Store Integration
│    │    │    ├─── OpenAI Embeddings (text-embedding-3-large)
│    │    │    ├─── Supabase Vector Store
│    │    │    └─── Document storage with metadata
│    │    │
│    │    └─── Document Management
│    │         ├─── Clear existing documents by URL
│    │         └─── Track last indexed timestamp
│    │
│    ├─── Query System
│    │    │
│    │    ├─── Context Stuffing Mode
│    │    │    ├─── Scrapes current page
│    │    │    ├─── Stores content in IndexedDB (browser storage)
│    │    │    ├─── Includes full page content in system prompt
│    │    │    └─── No vector store retrieval needed
│    │    │
│    │    └─── Retrieval Mode
│    │         │
│    │         ├─── Base Retrieval
│    │         │    ├─── Single semantic search query
│    │         │    ├─── Filters by page or site (based on query mode)
│    │         │    ├─── Returns top K documents
│    │         │    └─── Includes in system prompt
│    │         │
│    │         └─── Multi-Query Retrieval
│    │              ├─── Generates 3-5 similar queries using LLM
│    │              ├─── Performs semantic search for each query
│    │              ├─── Deduplicates results
│    │              ├─── Returns combined top K documents
│    │              └─── Includes in system prompt
│    │
│    ├─── Conversation Management
│    │    ├─── Session ID (unique per chat)
│    │    ├─── Message History Storage
│    │    │    ├─── Stores retrieved documents per message
│    │    │    ├─── Uses IndexedDB for persistence
│    │    │    └─── Links docs to message index
│    │    │
│    │    ├─── Context Injection
│    │    │    ├─── System prompt with current query context
│    │    │    ├─── Previous user messages with their context
│    │    │    └─── Maintains full conversation history
│    │    │
│    │    └─── New Chat
│    │         ├─── Generates new session ID
│    │         └─── Clears conversation thread
│    │
│    └─── LLM Integration
│         ├─── Supported Providers
│         │    ├─── OpenAI (GPT-4o, GPT-4o-mini, o1, o1-mini, o3-mini)
│         │    ├─── Anthropic (Claude 3.5 Sonnet, Claude 3.5 Haiku)
│         │    ├─── Google GenAI (Gemini 2.0 Flash, Gemini 2.0 Flash Thinking)
│         │    ├─── Together AI (DeepSeek R1, DeepSeek V3, Llama 3.3 70B)
│         │    └─── Ollama (Llama 3.3 70B local)
│         │
│         ├─── Dynamic Model Loading
│         │    ├─── Maps model names to providers
│         │    └─── Initializes correct chat model class
│         │
│         ├─── Streaming Responses
│         │    └─── Real-time token streaming to UI
│         │
│         └─── Special Handling
│              └─── o1 models (uses 'user' role instead of 'system')
│
└─── Data Storage
     ├─── Chrome Storage (Sync)
     │    ├─── API Keys
     │    ├─── Configuration settings
     │    └─── System prompts
     │
     ├─── IndexedDB (Browser)
     │    ├─── Scraped page content (context stuffing mode)
     │    ├─── Retrieved documents per message
     │    └─── Session-specific data
     │
     └─── Supabase (Cloud)
          ├─── Vector embeddings
          ├─── Document content
          └─── Document metadata (URL, indexed timestamp)
