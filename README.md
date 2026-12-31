AI Food Ordering Assistant

Personalized Conversational Food Ordering Using Generative AI

Project Overview

The AI Food Ordering Assistant is an intelligent conversational application designed to simplify the food ordering experience using Generative AI, Retrieval-Augmented Generation (RAG), and Model Context Protocol (MCP).

The application helps customers discover dishes based on their dietary preferences, budget, ingredients, and availability. It supports natural language interactions, personalized recommendations, real-time inventory verification, cart management, and transaction-based order processing.

Problem Statement

Traditional food ordering systems require customers to manually search menus, compare prices, verify ingredients, and manage their carts. This process can be time-consuming and inconvenient.

The proposed system addresses these challenges by providing an intelligent conversational assistant that connects AI-powered recommendations with verified database information.

Key Features

• Personalized food recommendations
• Natural language interaction
• Semantic menu search
• Vegetarian and non-vegetarian filtering
• Ingredient and allergen information
• Real-time inventory verification
• Automatic price calculation
• Intelligent cart management
• Explicit order confirmation
• Transaction-based order processing
• Downloadable PDF receipts

Technology Stack

• Programming Language – Python
• Frontend – Streamlit
• Backend – Python
• Large Language Model – OpenAI GPT-OSS 120B
• Inference Provider – Groq API
• Retrieval Framework – Custom Python RAG Pipeline
• Vector Database – ChromaDB
• Embedding Model – all-MiniLM-L6-v2
• MCP Client – Python MCP SDK
• MCP Server – FastMCP
• Database – MySQL
• PDF Generation – ReportLab
• Containerization – Docker
• Version Control – Git and GitHub

System Workflow

1. The customer enters a food-related request.
2. The AI model identifies the customer's intent.
3. RAG retrieves relevant menu information from ChromaDB.
4. MCP tools verify current prices and availability using MySQL.
5. The assistant recommends suitable dishes.
6. The customer adds or modifies cart items.
7. The system calculates the total amount.
8. The customer confirms the order.
9. MySQL processes the order and updates inventory through a transaction.
10. The system generates a downloadable PDF receipt.

Example Conversation

Customer: Suggest vegetarian food under ₹150.

Assistant: Veg Dosa is available for ₹60 and Idli for ₹30.

Customer: Add one Veg Dosa and two Idlis.

Assistant: Your cart total is ₹120.

Customer: Remove one Idli.

Assistant: Your updated cart total is ₹90. Would you like to confirm your order?

Customer: Yes, confirm my order.

Assistant: Your order has been placed successfully. Your PDF receipt is ready for download.

This conversation illustrates the expected application workflow.

Security and Reliability

• Secure API key management
• Input validation
• Stock availability verification
• Explicit customer confirmation
• Database transaction management
• Row-level locking
• COMMIT and ROLLBACK operations
• Exception handling
• Logging and retry mechanisms

Future Enhancements

• Online payment integration
• Multilingual voice ordering
• Personalized recommendations using order history
• Restaurant analytics dashboard
• Real-time order tracking
• Cloud deployment

Team Members

• Sri Karsheni S – Team Lead
• Sankareeshwari S – Team Member
• Vishwa V – Team Member
• Steena Ruya M – Team Member

Conclusion

The AI Food Ordering Assistant demonstrates the practical application of Generative AI, RAG, MCP, and MySQL in food ordering. The project combines conversational intelligence with database-driven operations to provide a personalized, efficient, and reliable food ordering experience.
