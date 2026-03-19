# Zava AI Shopping Assistant
# Architecture, Process Flow & Design Reference

> This document is a complete visual guide to how the application works.
> All diagrams use plain text/ASCII art so they render correctly everywhere -
> in VS Code, Notepad, PowerPoint, or printed on paper.
> Use this as the source of truth when building Visio or PowerPoint slides.

---

## QUICK SUMMARY - What Is This App?

Zava is a fictional paint and home-improvement brand. This application is an
AI-powered shopping assistant that customers talk to in a browser chat window.

The customer can:

  - Ask questions in plain English:   "What paint would look good in my kitchen?"
  - Upload a photo of their room:     "Here is my living room - what colours suit it?"
  - Get AI-generated room previews:   "Show me this room painted in Ocean Mist blue"
  - Check stock:                      "Is the Rustic Clay paint in stock?"
  - Manage a shopping cart:           "Add two tins of Pale Meadow to my cart"
  - Receive loyalty discounts:        The system automatically looks up their discount

The "magic" is that behind one chat window there are FIVE specialist AI agents.
A router (the Handoff Service) reads each message and silently decides which
agent should answer it - the customer never knows this is happening.

---

## TABLE OF CONTENTS

  1.  The Two Applications
  2.  High-Level Architecture Map
  3.  The Five Agents - Who They Are
  4.  How a Single Message is Processed (Step-by-Step)
  5.  Swim-Lane Diagram (Who Does What)
  6.  The Handoff Router - Decision Tree
  7.  The MCP Tool Layer
  8.  How Product Search Works
  9.  How Image Upload & Analysis Works
  10. How AI Image Generation Works
  11. How Customer Loyalty & Discounts Work
  12. How the Shopping Cart Works
  13. The A2A (Agent-to-Agent) Companion App
  14. Session State - What the App Remembers
  15. Azure Services Map
  16. Authentication & Security
  17. Observability & Monitoring
  18. How the App is Deployed
  19. Full File Structure
  20. All Environment Variables

---
---

## 1. THE TWO APPLICATIONS

This repo contains TWO separately deployable web applications:

  +--------------------------------------------------------------------------+
  |                                                                          |
  |   APPLICATION 1 - Main Chat App                  Port: 8000              |
  |   ----------------------------------                                     |
  |   File:    src/chat_app.py                                               |
  |   What:    The customer-facing shopping assistant chat interface.        |
  |            A browser connects via WebSocket and sends messages.          |
  |            The app orchestrates multiple AI agents to respond.           |
  |                                                                          |
  +--------------------------------------------------------------------------+

  +--------------------------------------------------------------------------+
  |                                                                          |
  |   APPLICATION 2 - A2A Product Manager            Port: 8001              |
  |   ------------------------------------                                   |
  |   File:    src/a2a/main.py                                               |
  |   What:    A standalone product helper that can be called by OTHER       |
  |            agents (machine-to-machine). It implements the A2A            |
  |            (Agent-to-Agent) protocol so any AI agent in the world        |
  |            can ask it about Zava products.                               |
  |                                                                          |
  +--------------------------------------------------------------------------+


---
---

## 2. HIGH-LEVEL ARCHITECTURE MAP

This shows every major component and how they connect.


    +==========================================================================+
    |                         CUSTOMER'S BROWSER                               |
    |   +----------+                                                           |
    |   | chat.html|  <- User types messages, uploads images, sees responses   |
    |   +----+-----+                                                           |
    +=======||=========================================================+
            ||  WebSocket (continuous two-way connection)
            ||
    +=======||==================  MAIN APP  ===================================+
    |       \/                    chat_app.py   (Port 8000)                    |
    |  +-------------+                                                         |
    |  |  WebSocket  |  Receives message, sends back response                  |
    |  |  Handler    |                                                         |
    |  +------+------+                                                         |
    |         |                                                                |
    |    +----+-----------------------------------------------+                |
    |    |  HANDOFF SERVICE  (handoff_service.py)             |                |
    |    |  --------------------------------------------------  |              |
    |    |  "Which agent should answer this message?"          |               |
    |    |  Calls a Foundry 'handoff' agent to classify intent |               |
    |    |  Output: agent name + confidence score              |               |
    |    +----+-----------------------------------------------+                |
    |         |  "Use this agent: [cora / interior_designer / ...]"            |
    |         |                                                                |
    |    +----+-----------------------------------------------+                |
    |    |  AGENT PROCESSOR  (agent_processor.py)             |                |
    |    |  --------------------------------------------------  |              |
    |    |  Sends the message to the chosen Foundry agent.     |               |
    |    |  If the agent needs a tool (e.g. search products),  |               |
    |    |  calls the MCP server and feeds results back.       |               |
    |    +----+-------------------+------------------------------+             |
    |         |                  |                                             |
    |    +----+----+    +--------+------------------------------------------+  |
    |    |  Azure  |    |  MCP INVENTORY SERVER  (mcp_inventory_server.py)  |  |
    |    |   AI    |    |  Mounted at /mcp-inventory/sse                    |  |
    |    | Foundry |    |  -------------------------------------------------|  |
    |    | Agents  |    |  4 Tools available:                               |  |
    |    |  (x5)   |    |    * get_product_recommendations -> Cosmos DB     |  |
    |    |         |    |    * check_product_inventory     -> In-memory     |  |
    |    |  Cora   |    |    * get_customer_discount       -> GPT + sim DB  |  |
    |    |  Int.D  |    |    * generate_product_image      -> gpt-image-1   |  |
    |    |  Inv.A  |    +---------------------------------------------------+  |
    |    |  Loyal  |                                                            |
    |    |  Cart   |                                                            |
    |    +----+----+                                                            |
    +=========||=================================================================+
              ||
    +=========||================  AZURE SERVICES  ==============================+
    |         ||                                                                 |
    |   +-----++------+  +------------+  +--------------+  +----------------+  |
    |   |  Azure      |  |   Azure    |  |    Azure     |  |    Azure       |  |
    |   |  OpenAI     |  |  Cosmos DB |  |    Blob      |  |   App Insights |  |
    |   |  GPT-4      |  |  (vector   |  |   Storage    |  |   (telemetry   |  |
    |   |  gpt-img-1  |  |   search)  |  |  (images)    |  |    & traces)   |  |
    |   |  Embeddings |  |            |  |              |  |                |  |
    |   +-------------+  +------------+  +--------------+  +----------------+  |
    +=============================================================================+


---
---

## 3. THE FIVE AGENTS - WHO THEY ARE

All agents live on Azure AI Foundry. Each has a system prompt (a .txt file
in the prompts/ folder) that tells it its role and how to respond.

  +-----------------------------------------------------------------------------+
  |                      THE FIVE FOUNDRY AGENTS                                |
  +-------------------------+---------------------------------------------------+
  |  AGENT NAME             |  WHAT IT DOES                                     |
  +-------------------------+---------------------------------------------------+
  |                         |                                                   |
  |  1. Cora                |  General shopping assistant. This is the          |
  |     (Default)           |  DEFAULT - every session starts here.             |
  |     Prompt: Shopper...  |  Answers general product questions, browses       |
  |     Tool: product search|  the catalogue. Has access to product search.     |
  |                         |                                                   |
  +-------------------------+---------------------------------------------------+
  |                         |                                                   |
  |  2. Interior Designer   |  Specialist for room design. Recommends           |
  |     Prompt: Interior... |  colour schemes and paint combinations.           |
  |     Tools: product      |  Can also GENERATE a new image of a room          |
  |            search +     |  showing the selected paint colours               |
  |            image create |  (uses gpt-image-1 model).                        |
  |                         |                                                   |
  +-------------------------+---------------------------------------------------+
  |                         |                                                   |
  |  3. Inventory Agent     |  Checks stock levels for specific products.       |
  |     Prompt: Inventory.. |  Input: a product ID (e.g. PROD0003)              |
  |     Tool: inventory     |  Output: quantity in stock + price                |
  |                         |                                                   |
  +-------------------------+---------------------------------------------------+
  |                         |                                                   |
  |  4. Customer Loyalty    |  Calculates the customer's personal discount.     |
  |     Prompt: Loyalty...  |  Runs ONCE in the background at session start.    |
  |     Tool: calc discount |  Looks up transaction history + loyalty tier,     |
  |                         |  then uses GPT to compute the right discount %.   |
  |                         |  Result surfaces after the first cart action.     |
  |                         |                                                   |
  +-------------------------+---------------------------------------------------+
  |                         |                                                   |
  |  5. Cart Manager        |  Manages the shopping cart entirely in            |
  |     Prompt: Cart...     |  conversation. No external tools needed -         |
  |     Tools: NONE         |  it reads the FULL history of the session         |
  |                         |  to know what's in the cart and then              |
  |                         |  adds, removes, or shows items.                   |
  |                         |                                                   |
  +-------------------------+---------------------------------------------------+

  Also on Foundry (used by the HandoffService, not a user-facing agent):

  +-------------------------+---------------------------------------------------+
  |  6. Handoff Agent       |  Reads the user's message and current context.    |
  |     (Internal router)   |  Returns structured JSON:                         |
  |                         |  {domain, is_domain_change, confidence, reason}   |
  |                         |  This is how the app silently picks which          |
  |                         |  of the 5 agents above should respond.            |
  +-------------------------+---------------------------------------------------+


---
---

## 4. HOW A SINGLE MESSAGE IS PROCESSED - STEP BY STEP

This is the complete lifecycle of one user message, from typing to response.


  USER TYPES: "What paint would look good in my kitchen? I have uploaded a photo."
  ---------------------------------------------------------------------------------

  STEP 1 - MESSAGE ARRIVES
  +-----------------------------------------------------------+
  |  WebSocket handler receives JSON:                        |
  |  {                                                       |
  |    message:    "What paint would look good...",          |
  |    image_url:  "https://...kitchen.jpg",                 |
  |    cart:       [],                                       |
  |    history:    "user: hi\nbot: Hello!..."                |
  |  }                                                       |
  +-----------------------------------------------------------+
                        |
                        v
  STEP 2 - IMAGE ANALYSIS (if image_url present)
  +-----------------------------------------------------------+
  |  Check image cache -> not cached yet                     |
  |  Call GPT-4 Vision with the image URL                    |
  |  Result: "A bright kitchen with white cabinets,          |
  |           natural light, terracotta floor tiles..."      |
  |  Cache this description for the rest of the session.     |
  |  Send user: "Analysing your image..." (immediate)        |
  +-----------------------------------------------------------+
                        |
                        v
  STEP 3 - BACKGROUND TASK (first message only)
  +-----------------------------------------------------------+
  |  On the VERY FIRST message of a session:                 |
  |  Silently start a background task to calculate           |
  |  the customer's loyalty discount (for CUST001).          |
  |  This runs in parallel - user is NOT waiting for it.     |
  +-----------------------------------------------------------+
                        |
                        v
  STEP 4 - INTENT CLASSIFICATION (HandoffService)
  +-----------------------------------------------------------+
  |  First message of session?                               |
  |    -> YES: automatically route to CORA (default)         |
  |    -> NO:  call Foundry Handoff Agent via LLM            |
  |            Result: { domain: "interior_designer",        |
  |                      confidence: 0.95,                   |
  |                      reasoning: "User has image..." }    |
  +-----------------------------------------------------------+
                        |
                        v
  STEP 5 - CONTEXT ENRICHMENT (for cora / interior_designer)
  +-----------------------------------------------------------+
  |  1. Get query embedding (vector) from Azure OpenAI       |
  |  2. Run vector search in Cosmos DB (top 8 products)      |
  |  3. Result: 8 relevant paint products with names,        |
  |             descriptions, prices, image URLs             |
  |                                                          |
  |  Build enriched_message:                                 |
  |    original message + image description + 8 products     |
  +-----------------------------------------------------------+
                        |
                        v
  STEP 6 - AGENT EXECUTION (AgentProcessor)
  +-----------------------------------------------------------+
  |  Create/reuse a Foundry conversation thread              |
  |  Post the enriched_message to the thread                 |
  |  Call: responses.create(agent_reference = "cora")        |
  |                                                          |
  |  Agent replies. If the agent calls a tool:               |
  |    -> AgentProcessor calls MCP server via SSE            |
  |    -> MCP server runs the tool                           |
  |    -> Result fed back to agent                           |
  |    -> Agent produces final text response                 |
  +-----------------------------------------------------------+
                        |
                        v
  STEP 7 - RESPONSE PARSING
  +-----------------------------------------------------------+
  |  Agent returns structured JSON:                          |
  |  {                                                       |
  |    "answer":    "For your bright kitchen I recommend...",|
  |    "products":  [{id, name, price, imageURL}, ...],      |
  |    "discount_percentage": "",                            |
  |    "cart":      []                                       |
  |  }                                                       |
  +-----------------------------------------------------------+
                        |
                        v
  STEP 8 - STATE UPDATE & SEND
  +-----------------------------------------------------------+
  |  * Append bot reply to chat_history (max 5 turns kept)   |
  |  * Append I/O pair to raw_io_history (max 100 entries)   |
  |  * Inject session_discount_percentage if already known   |
  |  * Send response JSON back via WebSocket                 |
  +-----------------------------------------------------------+
                        |
                        v
  USER SEES RESPONSE IN BROWSER


---
---

## 5. SWIM-LANE DIAGRAM - WHO DOES WHAT

Each vertical lane is a different component. Time flows downward.

  +----------+----------+----------+----------+----------+----------+
  | BROWSER  | WEBSOCKET| HANDOFF  | CONTEXT  |  AGENT   |   MCP   |
  |  (User)  | HANDLER  | SERVICE  | ENRICHER | PROCESSOR|  SERVER |
  +----------+----------+----------+----------+----------+----------+
  |          |          |          |          |          |         |
  | Send     |          |          |          |          |         |
  | message->| Receive  |          |          |          |         |
  |          | & parse  |          |          |          |         |
  |          |          |          |          |          |         |
  |          | Update   |          |          |          |         |
  |          | history  |          |          |          |         |
  |          |          |          |          |          |         |
  |          | Analyse  |          |          |          |         |
  |<---------|  image   |          |          |          |         |
  |"Analysing|          |          |          |          |         |
  | image..."|          |          |          |          |         |
  |          |          |          |          |          |         |
  |          |classify->|          |          |          |         |
  |          |  intent  | Classify |          |          |         |
  |          |          | via LLM  |          |          |         |
  |          |<---------|          |          |          |         |
  |          |agent_name|          |          |          |         |
  |          |          |          |          |          |         |
  |          |enrich----|--------->| Gen query|          |         |
  |          | context  |          | embedding|          |         |
  |          |          |          | + search |          |         |
  |          |          |          | Cosmos DB|          |         |
  |          |<---------|----------| 8 prods  |          |         |
  |          |          |          |          |          |         |
  |          |execute---|----------|--------->| Send msg |         |
  |          |  agent   |          |          | Foundry  |         |
  |          |          |          |          | agent    |         |
  |          |          |          |          |          |         |
  |          |          |          |          | If tool->| Run     |
  |          |          |          |          |  needed  | tool    |
  |          |          |          |          |<---------| result  |
  |          |          |          |          |          |         |
  |<---------|----------+----------+----------| Final    |         |
  | Response |          |          |          | response |         |
  | visible  |          |          |          |          |         |
  +----------+----------+----------+----------+----------+---------+


---
---

## 6. THE HANDOFF ROUTER - DECISION TREE

The HandoffService is the "brain" that decides which agent answers each message.


  Incoming user message
          |
          v
  +----------------------+
  |  Is this the FIRST   |
  |  message of the      |
  |  session?            |
  +-------+------+-------+
          |      |
        YES      NO
          |      |
          v      v
  +----------+  +-----------------------------------+
  | Route to |  |  Call Foundry Handoff Agent      |
  |   CORA   |  |  (LLM with structured output)    |
  | (default)|  |                                  |
  | conf=1.0 |  |  Input:  current domain + message|
  +----------+  |                                  |
                |  Output JSON:                    |
                |  { domain: "...",                |
                |    is_domain_change: true/false,  |
                |    confidence: 0.0-1.0,           |
                |    reasoning: "..." }             |
                +-----------------+-----------------+
                                  |
                     +------------v-----------+
                     | Classification error?  |
                     +------+----------+------+
                            | YES      | NO
                            v          v
                    +----------+  +-----------------------------------+
                    | Fallback |  |  What domain was returned?       |
                    | to SAME  |  +-------+-------+-------+----------+
                    | domain   |          |       |       |
                    | conf=0.3 |          v       v       v
                    +----------+       +-----+ +------+ +-----+ +-------+
                                       |cora | |inter.| |inv. | |cart_  |
                                       |     | |design| |agent| |manager|
                                       +-----+ +--+---+ +-----+ +-------+
                                                  |
                                 +----------------v----------------+
                                 | Does message involve CREATING   |
                                 | an image? ("show me", "paint    |
                                 | this room", "generate")         |
                                 +----------+----------+-----------+
                                            | YES      | NO
                                            v          v
                                   +-----------+  +----------------+
                                   | interior  |  |  interior      |
                                   | designer  |  |  designer      |
                                   | CREATE    |  |  (advice mode) |
                                   | IMAGE     |  +----------------+
                                   |           |
                                   | Bypasses  |
                                   | Agent     |
                                   | Processor |
                                   | Calls     |
                                   | gpt-img-1 |
                                   | directly  |
                                   +-----------+


  DOMAIN TRIGGER EXAMPLES:
  +--------------------------------+------------------------------------------+
  |  User says...                  |  Routed to...                            |
  +--------------------------------+------------------------------------------+
  |  "Hello" / "What paints..."   |  cora                                    |
  |  "What colour for my bedroom" |  interior_designer                       |
  |  "Paint this room blue"        |  interior_designer (image creation mode) |
  |  "Is Rustic Clay in stock?"    |  inventory_agent                         |
  |  "Add 2 tins to my cart"       |  cart_manager                            |
  |  "What's my discount?"         |  customer_loyalty                        |
  +--------------------------------+------------------------------------------+


---
---

## 7. THE MCP TOOL LAYER

MCP (Model Context Protocol) is the standard way agents call external tools.
The app has BOTH an MCP Server (exposes tools) and an MCP Client (calls tools).
They run INSIDE THE SAME PROCESS - the client calls the server over local HTTP.


  HOW MCP WORKS IN THIS APP:

  +------------------------------------------------------------------+
  |  Foundry Agent decides it needs a tool                           |
  |  e.g. "I need product recommendations for this query"            |
  +-------------------------------+----------------------------------+
                                  |
                                  v
  +------------------------------------------------------------------+
  |  Agent Processor receives function_call in response              |
  |  Calls the matching wrapper function:                            |
  |  mcp_product_recommendations(question)                           |
  +-------------------------------+----------------------------------+
                                  |
                                  v  (HTTP SSE request)
  +------------------------------------------------------------------+
  |  MCP Client  (MCPShopperToolsClient)                             |
  |  Calls: session.call_tool("get_product_recommendations", {...})  |
  |  via SSE connection to http://localhost:8000/mcp-inventory/sse   |
  +-------------------------------+----------------------------------+
                                  |
                                  v  (goes to same process!)
  +------------------------------------------------------------------+
  |  MCP Server  (FastMCP, mounted in the same FastAPI app)          |
  |  Handles the tool request                                        |
  +------+------------+-------------+------------------+-------------+
         |            |             |                  |
         v            v             v                  v
  +----------+  +-----------+  +----------+  +----------------+
  | aiSearch |  | inventory |  | discount |  |  imageCreation |
  | Tools.py |  | Check.py  |  | Logic.py |  |  Tool.py       |
  |          |  |           |  |          |  |                |
  | Cosmos DB|  | In-memory |  | GPT-4 +  |  | gpt-image-1   |
  | vector   |  | dict of   |  | simulated|  | + Blob Storage |
  | search   |  | 54 prods  |  | DB data  |  |                |
  +----------+  +-----------+  +----------+  +----------------+


  THE 4 MCP TOOLS:
  +----------------------------------+-----------------------------------------+
  |  Tool Name                       |  What it does                           |
  +----------------------------------+-----------------------------------------+
  |  get_product_recommendations     |  Takes a natural language query,        |
  |                                  |  converts it to a vector embedding,     |
  |                                  |  runs vector similarity search in       |
  |                                  |  Cosmos DB, returns top 8 products      |
  +----------------------------------+-----------------------------------------+
  |  check_product_inventory         |  Looks up product ID (e.g. PROD0003)   |
  |                                  |  in an in-memory dictionary.            |
  |                                  |  Returns stock quantity + price.        |
  +----------------------------------+-----------------------------------------+
  |  get_customer_discount           |  Simulates database lookup of customer  |
  |                                  |  transaction history + loyalty profile. |
  |                                  |  GPT-4 calculates personalised discount.|
  +----------------------------------+-----------------------------------------+
  |  generate_product_image          |  Sends text prompt + existing image to  |
  |                                  |  gpt-image-1 API. Gets back base64 PNG. |
  |                                  |  Uploads to Azure Blob Storage.         |
  |                                  |  Returns public HTTPS URL.              |
  +----------------------------------+-----------------------------------------+


  THE 5 MCP PROMPTS (agent system prompts, served via MCP protocol):
  +------------------------------------------------------------------------+
  |   agentPrompt("cora")              -> ShopperAgentPrompt.txt           |
  |   agentPrompt("interior_designer") -> InteriorDesignAgentPrompt.txt    |
  |   agentPrompt("inventory")         -> InventoryAgentPrompt.txt         |
  |   agentPrompt("customer_loyalty")  -> CustomerLoyaltyAgentPrompt.txt   |
  |   agentPrompt("discount_logic")    -> DiscountLogicPrompt.txt          |
  +------------------------------------------------------------------------+


---
---

## 8. HOW PRODUCT SEARCH WORKS

When Cora or the Interior Designer needs to recommend products, they use
vector (semantic) search against Azure Cosmos DB.


  PRODUCT RECOMMENDATION FLOW:

  INPUT: User message + (optionally) image description

  "What paint for my kitchen?"
  + "A bright kitchen, white cabinets, terracotta floor..."
  + "paint accessories, drop cloths, painters tape"  <- always added
               |
               v
  +--------------------------------------------+
  |  STEP 1: Generate Embedding                |
  |                                            |
  |  POST to Azure OpenAI embeddings endpoint  |
  |  Returns: a vector of ~1500 floats         |
  |  [0.023, -0.189, 0.445, ...]               |
  +-------------------+------------------------+
                      |
                      v
  +--------------------------------------------+
  |  STEP 2: Vector Search in Cosmos DB        |
  |                                            |
  |  SELECT id, ProductID, ProductName,        |
  |    ProductCategory, Description,           |
  |    ImageURL, PunchLine, Price              |
  |  FROM c                                    |
  |  ORDER BY VECTORDISTANCE                   |
  |    (c.request_vector, @vector)             |
  |  OFFSET 0 LIMIT 8                          |
  |                                            |
  |  Each product in the DB already has        |
  |  its own pre-computed embedding vector.    |
  +-------------------+------------------------+
                      |
                      v
  +--------------------------------------------+
  |  STEP 3: Return to Agent                   |
  |                                            |
  |  8 most similar products returned:         |
  |  [{ProductName: "Pale Meadow",             |
  |    Price: 29.99,                           |
  |    Category: "Paint",                      |
  |    Description: "A soft green...",         |
  |    ImageURL: "https://..."}, ...]          |
  |                                            |
  |  These are appended to the agent's         |
  |  input message as context.                 |
  +--------------------------------------------+


---
---

## 9. HOW IMAGE UPLOAD & ANALYSIS WORKS

  IMAGE ANALYSIS FLOW:

  USER uploads a photo of their room.
  Browser sends the image URL in the WebSocket message.

               +---------------------+
               |  image_url received |
               +----------+----------+
                          |
                          v
             +-------------------------+
             |   Is URL already in     |
             |   image_cache?          |
             +------+----------+-------+
                    | YES      | NO
                    v          v
            +----------+  +--------------------------------+
            |  Use     |  |  Call GPT-4 Vision             |
            |  cached  |  |  with image URL as content     |
            |  descrip |  |                                |
            | (instant)|  |  Returns: text description of  |
            +-----+----+  |  room, colours, light, details |
                  |       +-------------+------------------+
                  |                     |
                  |                     v
                  |          +---------------------+
                  |          |  Store in cache      |
                  |          |  image_cache[url] =  |
                  |          |     description      |
                  |          +----------+----------+
                  |                     |
                  +----------+----------+
                             |
                             v
          Image description is used for:

          1. PRODUCT SEARCH  -----> Added to Cosmos DB search query
          2. AGENT CONTEXT   -----> Added to agent's input message
          3. IMAGE CREATION  -----> Used as input for gpt-image-1


  IMPORTANT - CACHING:
  The same image URL will NEVER be analysed twice in a session.
  The description is stored in a dictionary and reused instantly.
  This saves API cost and speeds up responses.


---
---

## 10. HOW AI IMAGE GENERATION WORKS

When a user asks to see their room painted in a specific colour, the app
generates a photorealistic edited version of their photo.


  AI ROOM IMAGE GENERATION FLOW:

  USER SAYS: "Paint this room in Ocean Mist colour"
  (with a photo of their room already uploaded)

  1. HandoffService classifies as: interior_designer_create_image

  2. Send immediate feedback to user:
     "Creating your image, please wait..."

  3. Get image description from cache
     enriched_prompt = "Paint this room Ocean Mist" +
                        " A bright kitchen with white cabinets..."

  4. Call gpt-image-1 API:
     POST /openai/deployments/{deployment}/images/edits
     Body:
     {
       "prompt": enriched_prompt + BRAND_HEXCODES,
       "n": 1,
       "size": "1536x1024",
       "quality": "medium"
     }

     BRAND_HEXCODES is a fixed string appended to EVERY image request:
     "Hexcodes to strictly follow for paint:
      Pale Meadow: #b6c9bb, Tranquil Lavender: #bdb4bf, ...
      [27 brand colours total]
      If image is outside these colours, reject the request."

  5. API returns: base64-encoded PNG image

  6. Decode base64 -> PIL Image object

  7. Upload to Azure Blob Storage:
     Container: "zava"
     Blob name: "image_{random_uuid}.png"
     Auth: DefaultAzureCredential (Managed Identity)
     Returns: public HTTPS URL

  8. Send response to browser:
     {
       "answer": "Here is the requested image",
       "image_url": "https://{account}.blob.core.windows.net/...",
       "discount_percentage": "32.4%",
       "cart": []
     }

  Browser displays the AI-generated room image inline in the chat.


---
---

## 11. HOW CUSTOMER LOYALTY & DISCOUNTS WORK

The loyalty system runs entirely in the background - the customer never has
to ask for their discount. It is calculated automatically and revealed at
the right moment.


  LOYALTY DISCOUNT TIMELINE:

  SESSION START
  =============
  Customer sends first message.
  App IMMEDIATELY starts a background thread for loyalty calculation.
  The user's main request is NOT delayed.

  ------------------------------------------------------------------
  BACKGROUND THREAD (runs in parallel)
  ------------------------------------------------------------------

  STEP 1 - Simulate SQL Database Query
  +------------------------------------------------------------------------+
  |  CustomerID = "CUST001"                                                |
  |  Simulated SQL result: total_spent_this_year = $524.21                 |
  |  (In production: real Azure SQL / Microsoft Fabric SQL endpoint)       |
  +------------------------------------------------------------------------+
                              |
  STEP 2 - Simulate Loyalty Profile Lookup
  +------------------------------------------------------------------------+
  |  CustomerID = "CUST001"                                                |
  |  Simulated Fabric Lakehouse result:                                    |
  |    Name:     Bruno                                                     |
  |    Tier:     Platinum                                                  |
  |    Discount: 32.4%                                                     |
  |    Tenure:   5 years                                                   |
  |    Churn:    0 (loyal customer)                                        |
  +------------------------------------------------------------------------+
                              |
  STEP 3 - GPT Calculates Personalised Discount
  +------------------------------------------------------------------------+
  |  Feeds transaction_info + loyalty_profile to GPT-4                    |
  |  using the DiscountLogicPrompt.txt system prompt                       |
  |  GPT returns structured response with:                                 |
  |    discount_percentage, message, loyalty_tier                          |
  +------------------------------------------------------------------------+
                              |
  RESULT STORED:
  session_discount_percentage = "32.4%"
  session_loyalty_response = {answer, discount_percentage, agent}

  ------------------------------------------------------------------
  DELIVERY (Triggered by first cart action)
  ------------------------------------------------------------------

  When the customer FIRST uses the cart_manager agent:
    1. Cart manager responds with the cart update
    2. App ALSO sends the loyalty message (only once per session)
    3. All subsequent responses include discount_percentage in JSON

  WHY THIS DESIGN?
  The loyalty message is most useful when the customer is
  actively adding items to their cart - it feels like a natural
  "by the way, you have a 32.4% discount" moment.


---
---

## 12. HOW THE SHOPPING CART WORKS

The Cart Manager agent is unique - it has NO tool calls. Instead, it receives
the ENTIRE session history as context and decides what the cart should contain.


  CART MANAGEMENT DESIGN:

  The app maintains two histories:

  chat_history    - last 5 conversation turns (trimmed for brevity)
  raw_io_history  - up to 100 complete input/output pairs
                   (includes every cart state ever returned)

  When a message is routed to cart_manager, the agent receives:

  +----------------------------------------------------------------+
  |  agent_context = user_message + "\n\nRAW_IO_HISTORY:\n" +     |
  |                  json(list(raw_io_history))                    |
  +----------------------------------------------------------------+

  This means the cart_manager can SEE:
    * Every message the user has ever sent this session
    * Every response from every agent
    * Every previous cart state

  From this, it determines the CORRECT current state of the cart
  and returns it in its response JSON.

  EXAMPLE CART EVOLUTION:
  +----+------------------------------+--------------------------------------+
  |Turn|  User says...                |  Cart state returned                 |
  +----+------------------------------+--------------------------------------+
  |  1 | "Add 2 tins of Ocean Mist"   | [{name: Ocean Mist, qty: 2, $84.83}] |
  |  2 | "Actually, change it to 1"   | [{name: Ocean Mist, qty: 1, $84.83}] |
  |  3 | "Also add painters tape"     | [{name: Ocean Mist, qty: 1, $84.83}, |
  |    |                              |  {name: Painter's Tape, qty:1, $3.99}]|
  +----+------------------------------+--------------------------------------+

  The persistent_cart is updated after EVERY cart_manager response
  and stored in the session for the lifetime of the WebSocket.


---
---

## 13. THE A2A (AGENT-TO-AGENT) COMPANION APP

This is a completely separate FastAPI application that implements the
A2A protocol - an open standard for AI agents to talk to each other.


  A2A APP STRUCTURE  (src/a2a/main.py - Port 8001)

  +--------------------------------------------------------------------------+
  |  WHO CAN CALL THIS?                                                      |
  |  Any A2A-compatible agent in the world can discover and call             |
  |  this app. For example: the main Cora agent could call this              |
  |  to get detailed product information.                                    |
  +--------------------------------------------------------------------------+

  AGENT CARD  (exposed so other agents can discover capabilities):
  +--------------------------------------------------------------------------+
  |  Name:         Zava Product Helper                                       |
  |  Description:  Comprehensive product info and recommendations            |
  |  Skill ID:     product_helper_sk                                         |
  |  Capabilities: streaming=true                                             |
  |  Examples:                                                                |
  |    "Which paint roller is best for smooth surfaces?"                     |
  |    "Sell me on the benefits of the Zava paint sprayer."                  |
  |    "What are the three most popular colours of paint?"                   |
  +--------------------------------------------------------------------------+

  REQUEST FLOW:

  External Agent
       |
       |  A2A Protocol (HTTP+JSON)
       v
  +------------+
  | /a2a/*     |  A2AStarletteApplication
  | endpoints  |
  +-----+------+
        |
        v
  +----------------------------------+
  |  DefaultRequestHandler           |
  |  InMemoryTaskStore               |
  |  InMemoryPushNotificationConfig  |
  +----------------+-----------------+
                   |
                   v
  +----------------------------------+
  |  AgentFramework                  |
  |  ProductManagementExecutor       |
  |  product_management_agent.py     |
  +----------------+-----------------+
                   |
                   v
          Azure AI Foundry / GPT-4
          (answers product questions)


---
---

## 14. SESSION STATE - WHAT THE APP REMEMBERS

Every WebSocket connection is a "session". The app keeps several pieces of
state in memory for the lifetime of that connection.


  SESSION VARIABLES - created fresh for every new WebSocket connection:

  +-----------------------------+----------+---------------------------------+
  |  Variable                   |  Type    |  Purpose                        |
  +-----------------------------+----------+---------------------------------+
  |  chat_history               | deque(5) | Last 5 user/bot turns.          |
  |                             |          | Used by Cora for context.        |
  +-----------------------------+----------+---------------------------------+
  |  raw_io_history             |deque(100)| Full input/output log.          |
  |                             |          | Used by cart_manager to          |
  |                             |          | reconstruct cart state.         |
  +-----------------------------+----------+---------------------------------+
  |  persistent_cart            | list     | The current shopping cart.      |
  |                             |          | Updated by cart_manager.        |
  |                             |          | Included in EVERY response.     |
  +-----------------------------+----------+---------------------------------+
  |  persistent_image_url       | string   | The last uploaded image URL.    |
  |                             |          | Used for image generation.      |
  +-----------------------------+----------+---------------------------------+
  |  image_cache                | dict     | URL -> description mapping.     |
  |                             |          | Avoids re-analysing images.     |
  +-----------------------------+----------+---------------------------------+
  |  session_discount_percentage| string   | e.g. "32.4%"                   |
  |                             |          | Set once by loyalty agent.      |
  |                             |          | Added to all responses.         |
  +-----------------------------+----------+---------------------------------+
  |  session_loyalty_response   | dict     | Full loyalty response JSON.     |
  |                             |          | Sent only once, after           |
  |                             |          | first cart action.              |
  +-----------------------------+----------+---------------------------------+
  |  customer_loyalty_executed  | bool     | Ensures loyalty calculation     |
  |                             |          | only runs ONCE per session.     |
  +-----------------------------+----------+---------------------------------+
  |  loyalty_response_sent      | bool     | Ensures loyalty message is      |
  |                             |          | sent at most once.              |
  +-----------------------------+----------+---------------------------------+
  |  bad_prompts                | set      | Flagged prompts, replaced with  |
  |                             |          | <redacted> in history.          |
  +-----------------------------+----------+---------------------------------+

  SESSION STATE LIFECYCLE:

  WebSocket CONNECTS
       |
       v
  ALL variables initialised to empty/False/None
       |
       +---> Message 1 arrives
       |          Customer loyalty background task starts
       |          chat_history gets first entry
       |          (if image) image_cache gets first entry
       |
       +---> Message 2, 3, 4...
       |          Each message may update:
       |            persistent_cart (if cart_manager responds)
       |            session_discount_percentage (if loyalty ready)
       |            persistent_image_url (if new image uploaded)
       |            image_cache (new images analysed)
       |
       +---> First cart action
       |          Loyalty message sent (if background task done)
       |          loyalty_response_sent = True
       |
       v
  WebSocket DISCONNECTS
       Session duration logged
       All variables garbage collected


---
---

## 15. AZURE SERVICES MAP

  ALL AZURE SERVICES USED:

  +--------------------------------------------------------------------------+
  |  AZURE AI FOUNDRY                                                        |
  |  -----------------                                                        |
  |  Hosts all AI agents (Cora, Interior Designer, Inventory,                |
  |  Customer Loyalty, Cart Manager, Handoff).                               |
  |  Accessed via: AIProjectClient(endpoint, DefaultAzureCredential)         |
  |  Provides: get_openai_client() for API calls                             |
  +--------------------------------------------------------------------------+

  +--------------------------------------------------------------------------+
  |  AZURE OPENAI                                                            |
  |  ------------                                                             |
  |  GPT-4 deployment      - chat, vision, handoff, discount logic           |
  |  Embedding deployment  - converts text to vectors for search             |
  |  gpt-image-1 deployment- generates/edits room images                     |
  +--------------------------------------------------------------------------+

  +--------------------------------------------------------------------------+
  |  AZURE COSMOS DB                                                         |
  |  ---------------                                                          |
  |  Stores the product catalogue (54 products in simulation).               |
  |  Each product has a pre-computed vector embedding.                       |
  |  Vector similarity search finds the most relevant products               |
  |  for any natural language query.                                         |
  |  Auth: DefaultAzureCredential first, then COSMOS_KEY fallback            |
  +--------------------------------------------------------------------------+

  +--------------------------------------------------------------------------+
  |  AZURE BLOB STORAGE                                                      |
  |  ------------------                                                       |
  |  Container: "zava"                                                       |
  |  Stores every AI-generated room image.                                   |
  |  Each image saved as image_{uuid}.png                                    |
  |  Public URL returned to user's browser.                                  |
  |  Auth: DefaultAzureCredential, fallback to connection string             |
  +--------------------------------------------------------------------------+

  +--------------------------------------------------------------------------+
  |  AZURE MONITOR / APPLICATION INSIGHTS                                    |
  |  ------------------------------------                                     |
  |  Receives all telemetry from the app.                                    |
  |  Every OpenAI API call is automatically traced.                          |
  |  Custom spans for: agent execution, intent classification,               |
  |  loyalty calculation, WebSocket sessions.                                |
  +--------------------------------------------------------------------------+

  +--------------------------------------------------------------------------+
  |  AZURE MANAGED IDENTITY                                                  |
  |  ----------------------                                                   |
  |  DefaultAzureCredential is used everywhere.                              |
  |  In production (Azure Web App / Container):                              |
  |    Managed Identity provides access automatically - no keys needed.      |
  |  In development (local laptop):                                          |
  |    Falls back to API keys stored in .env file.                           |
  +--------------------------------------------------------------------------+


---
---

## 16. AUTHENTICATION & SECURITY

  AUTH STRATEGY: "Try Managed Identity first, fall back to keys"

  FOR EACH SERVICE:

  Cosmos DB:
  1. Try: DefaultAzureCredential()  --> can list databases? --> USE IT
  2. Else: Try COSMOS_KEY           --> key present?        --> USE IT
  3. Else: RuntimeError

  Blob Storage:
  1. Try: DefaultAzureCredential()  --> success?            --> USE IT
  2. Else: Try blob_connection_string from .env
  3. Else: Exception

  Azure AI Foundry & OpenAI:
  Always:  DefaultAzureCredential via AIProjectClient
           project_client.get_openai_client() returns authenticated client


  BAD PROMPT REDACTION:
  ---------------------
  The session maintains a bad_prompts set.
  Any prompt flagged as harmful is stored and REPLACED with
  <redacted> in all subsequent chat history lookups.
  This prevents prompt injection attacks via history replay.


---
---

## 17. OBSERVABILITY & MONITORING

Every important action in the app generates telemetry sent to Azure
Application Insights. Here is what gets traced:

  AUTO-TRACED (OpenAIInstrumentor - zero code needed):
  ----------------------------------------------------
  * ALL Azure OpenAI API calls
    (every chat completion, embedding, image generation)

  CUSTOM SPANS (tracer.start_as_current_span):
  --------------------------------------------
  * "Handoff Intent Classification"
    -> logs which agent was selected + confidence score
  * "{Agent} Agent Call"
    -> logs per-agent execution (e.g. "Cora Agent Call")
  * "Run Customer Loyalty Thread"
    -> logs discount calculation pipeline
  * "Connection Established"
    -> logs WebSocket session start with timestamp

  @trace_function() DECORATOR:
  ----------------------------
  * calculate_discount()  - the outer discount workflow

  SPAN ATTRIBUTES (custom data attached to traces):
  -------------------------------------------------
  * "Customer ID Detected"    - in get_transaction_data()
  * "data_fetch_id"           - in fetch_loyalty_profile_data()
  * "discount_logic_response" - the GPT discount output

  PERFORMANCE TIMING (log_timing calls):
  --------------------------------------
  * Message Parsing        - how long JSON parsing took
  * Image Analysis         - how long GPT-4 Vision took
  * Product Recommendations- how long Cosmos search took
  * Handoff Processing     - how long intent classification took
  * Agent Execution        - total agent round-trip time
  * History Parsing        - how long chat history parsing took


---
---

## 18. HOW THE APP IS DEPLOYED

  INFRASTRUCTURE (One-time setup):
  ---------------------------------
  src/infra/DeployAzureResources.bicep
  ->  Provisions: Cosmos DB, Blob Storage, App Insights,
                  Azure OpenAI deployments, App Service

  AGENT INITIALISATION (One-time per agent):
  -------------------------------------------
  src/app/agents/*_initializer.py
  ->  Creates agents on Azure AI Foundry with:
        * System prompt (from prompts/*.txt)
        * Tool definitions (FunctionTool objects)
        * GPT model assignment
        -> Agent ID (GUID) saved to environment variables

  DATA INGEST (One-time):
  -----------------------
  src/pipelines/ingest_to_cosmos.py
  ->  Reads product_catalog.json
      Generates vector embeddings for each product
      Uploads to Cosmos DB container

  CI/CD (Automated on every git push):
  -------------------------------------
  .github/workflows/0501_deployment.yml

  +--------------------------------------------+
  |  git push to main                          |
  |       |                                    |
  |       v                                    |
  |  docker build (from src/Dockerfile)        |
  |       |                                    |
  |       v                                    |
  |  docker push (Azure Container Registry)    |
  |       |                                    |
  |       v                                    |
  |  Deploy to Azure Web App / Container       |
  +--------------------------------------------+

  RUNTIME STARTUP SEQUENCE:
  -------------------------
  1.  uvicorn starts on port $PORT (default 8000)
  2.  load_dotenv() - reads .env / App Service env vars
  3.  validate_env_vars() - fails fast if anything missing
  4.  AIProjectClient + DefaultAzureCredential initialised
  5.  HandoffService initialised (lazy_classification=True)
  6.  MCP inventory server mounted at /mcp-inventory/sse
  7.  FastAPI app starts serving:
        GET  /          -> chat.html
        GET  /health    -> health check JSON
        WS   /ws        -> WebSocket chat handler
        GET  /mcp-inventory/sse -> MCP server


---
---

## 19. FULL FILE STRUCTURE

  src/
  |
  +-- chat_app.py                 * MAIN ENTRY POINT
  |                                 FastAPI app, WebSocket handler,
  |                                 all orchestration logic (652 lines)
  |
  +-- chat.html                     Browser chat UI (served at GET /)
  +-- Dockerfile                    Container build file
  +-- requirements.txt              Python dependencies
  +-- env_sample.txt                Template showing all required .env vars
  |
  +-- app/                        --- CORE APPLICATION MODULE ---
  |   |
  |   +-- agents/
  |   |   +-- agent_processor.py  * AgentProcessor class
  |   |   |                         Sends messages to Foundry agents
  |   |   |                         Handles tool calls (MCP wrapper funcs)
  |   |   |                         404 lines
  |   |   |
  |   |   +-- agent_initializer.py  Helper: creates an agent on Foundry
  |   |   +-- shopperAgent_initializer.py         Run once -> creates Cora
  |   |   +-- interiorDesignAgent_initializer.py  Run once -> Interior Designer
  |   |   +-- inventoryAgent_initializer.py       Run once -> Inventory Agent
  |   |   +-- customerLoyaltyAgent_initializer.py Run once -> Loyalty Agent
  |   |   +-- cartManagerAgent_initializer.py     Run once -> Cart Manager
  |   |   +-- handoffAgent_initializer.py         Run once -> Handoff Agent
  |   |
  |   +-- servers/
  |   |   +-- mcp_inventory_server.py  * FastMCP server
  |   |   |                               Exposes 4 tools + 5 prompt templates
  |   |   |                               Mounted at /mcp-inventory/sse
  |   |   +-- mcp_inventory_client.py  * MCPShopperToolsClient
  |   |                                   Connects to MCP server via SSE
  |   |
  |   +-- tools/
  |       +-- aiSearchTools.py          Cosmos DB vector search (131 lines)
  |       +-- inventoryCheck.py         In-memory inventory (54 products)
  |       +-- discountLogic.py          GPT-powered discount calculation
  |       +-- imageCreationTool.py      gpt-image-1 + Blob Storage upload
  |       +-- understandImage.py        GPT-4 Vision image description
  |
  +-- services/
  |   +-- agent_service.py          AgentProcessor factory + cache
  |   +-- handoff_service.py      * HandoffService - intent classification
  |   |                             & domain routing (223 lines)
  |   +-- fallback_service.py       Fallback response handling
  |
  +-- utils/
  |   +-- env_utils.py              Load + validate all environment variables
  |   +-- history_utils.py          Parse, clean, and redact chat history
  |   +-- log_utils.py              Timing log helper functions
  |   +-- message_utils.py          Rotating message pools, fast JSON
  |   +-- performance_utils.py      Performance measurement helpers
  |   +-- response_utils.py         Parse agent responses, extract products
  |   +-- storage_utils.py        * Azure Blob Storage manager (212 lines)
  |
  +-- prompts/                    --- AGENT SYSTEM PROMPTS ---
  |   +-- ShopperAgentPrompt.txt        Cora's personality & instructions
  |   +-- InteriorDesignAgentPrompt.txt Interior Designer instructions
  |   +-- InventoryAgentPrompt.txt      Inventory Agent instructions
  |   +-- CustomerLoyaltyAgentPrompt.txt Loyalty Agent instructions
  |   +-- CartManagerPrompt.txt         Cart Manager instructions
  |   +-- HandoffAgentPrompt.txt        Router agent instructions
  |   +-- DiscountLogicPrompt.txt       Instructions for discount GPT call
  |   +-- aiSearchToolPrompt.txt        Template for search result formatting
  |
  +-- data/
  |   +-- product_catalog.json          54 products (source data for Cosmos)
  |   +-- custom_attack_prompts.json    Red-team adversarial test prompts
  |   +-- handoff_service_evaluation_grounded.jsonl  Evaluation test dataset
  |
  +-- infra/
  |   +-- DeployAzureResources.bicep    Full Azure infra as code
  |   +-- updateRgTags.bicep            Resource group tag updates
  |
  +-- pipelines/
  |   +-- ingest_to_cosmos.py           One-time product data upload script
  |
  +-- workflows/
  |   +-- 0501_deployment.yml           GitHub Actions: main app CI/CD
  |   +-- 0502_sample_agent_deployment.yml  GitHub Actions: agent init
  |
  +-- a2a/                           --- A2A COMPANION APP ---
      |                                 Separate FastAPI app (Port 8001)
      +-- main.py                 * Entry point, mounts A2A + static + API
      +-- gunicorn.conf.py          Gunicorn production server config
      +-- agent/
      |   +-- a2a_server.py         A2AServer class + AgentCard definition
      |   +-- agent_executor.py     AgentFramework executor
      |   +-- product_management_agent.py  Product question answering
      +-- api/
      |   +-- chat.py               REST /api/chat endpoint
      +-- static/                   CSS, JavaScript for web UI
      +-- templates/                Jinja2 HTML templates


---
---

## 20. ALL ENVIRONMENT VARIABLES

  REQUIRED (App will refuse to start if any are missing):
  +-----------------------------------------+------------------------------------+
  |  Variable                               |  What it is                        |
  +-----------------------------------------+------------------------------------+
  |  FOUNDRY_ENDPOINT                       |  Azure AI Foundry project URL       |
  |  FOUNDRY_KEY                            |  Foundry API key                    |
  |  FOUNDRY_API_VERSION                    |  Foundry API version string         |
  |  APPLICATIONINSIGHTS_CONNECTION_STRING  |  App Insights connection string     |
  +-----------------------------------------+------------------------------------+
  |  gpt_endpoint                           |  Azure OpenAI endpoint URL          |
  |  gpt_deployment                         |  GPT-4 deployment name              |
  |  gpt_api_key                            |  Azure OpenAI API key               |
  |  gpt_api_version                        |  API version (e.g. 2024-12-01)      |
  +-----------------------------------------+------------------------------------+
  |  phi_4_endpoint                         |  Phi-4 multimodal model endpoint    |
  |  phi_4_deployment                       |  Phi-4 deployment name              |
  |  phi_4_api_key                          |  Phi-4 API key                      |
  |  phi_4_api_version                      |  Phi-4 API version                  |
  +-----------------------------------------+------------------------------------+
  |  MCP_SERVER_URL                         |  URL of MCP SSE endpoint            |
  |                                         |  Default: http://localhost:8000/    |
  |                                         |           mcp-inventory/sse         |
  +-----------------------------------------+------------------------------------+

  OPTIONAL (App still starts; some features may be limited):
  +-----------------------------------------+------------------------------------+
  |  cora                                   |  Agent ID (GUID) for Cora           |
  |  interior_designer                      |  Agent ID for Interior Designer     |
  |  inventory_agent                        |  Agent ID for Inventory Agent       |
  |  customer_loyalty                       |  Agent ID for Loyalty Agent         |
  |  cart_manager                           |  Agent ID for Cart Manager          |
  +-----------------------------------------+------------------------------------+
  |  embedding_endpoint                     |  Azure OpenAI embedding endpoint    |
  |  embedding_deployment                   |  Embedding model name               |
  |  embedding_api_key                      |  Embedding API key                  |
  |  embedding_api_version                  |  Embedding API version              |
  +-----------------------------------------+------------------------------------+
  |  COSMOS_ENDPOINT                        |  Cosmos DB account URL              |
  |  COSMOS_KEY                             |  Cosmos DB key (fallback auth)      |
  |  DATABASE_NAME                          |  Cosmos DB database name            |
  |  CONTAINER_NAME                         |  Cosmos DB container name           |
  +-----------------------------------------+------------------------------------+
  |  gpt-image-1-endpoint                   |  Image generation endpoint          |
  |  gpt-image-1-deployment                 |  gpt-image-1 deployment name        |
  |  gpt-image-1-api_version                |  Image API version                  |
  |  subscription_key                       |  Subscription key (image API)       |
  +-----------------------------------------+------------------------------------+
  |  storage_account_name                   |  Azure Storage account name         |
  |  storage_container_name                 |  Blob container name (default: zava)|
  |  blob_connection_string                 |  Connection string (dev fallback)   |
  +-----------------------------------------+------------------------------------+
  |  PORT                                   |  App HTTP port (default: 8000)      |
  +-----------------------------------------+------------------------------------+


---

End of Architecture Document - Zava AI Shopping Assistant
Source: TechWorkshop-L300-AI-Apps-and-agents repository
