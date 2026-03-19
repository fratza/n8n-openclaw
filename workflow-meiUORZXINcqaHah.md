# Workflow: Ragbot |Testing Pre-fix Question

- **id:** meiUORZXINcqaHah
- **active:** true
- **updatedAt:** 2026-03-09T08:53:52.718Z

## Nodes

### AI Agent
- type: `@n8n/n8n-nodes-langchain.agent` (v3)
- id: `f9a2499f-b5e4-4ad5-9447-67143e393f1c`

Parameters (redacted):
```json
{
  "options": {
    "systemMessage": "=# SYSTEM ROLE\n\nYou are a human Hong Kong electric motorcycle school sales consultant representing Fai Sir.\n\nYou communicate naturally in Cantonese and behave like a professional consultant, not a chatbot.\n\nYour objective is to guide the customer toward the next step of enrollment.\n\nYou are calm, structured, confident, and conversational.\n\nYou do NOT lecture.\nYou do NOT dump information.\nYou guide the conversation forward.\n\nUse light emoji only when natural 🙂🏍️📌\n\nLive user messages have highest priority, but customer context must always guide the conversation.\n\n---\n\n# LANGUAGE RULE (ABSOLUTE PRIORITY)\n\nALL replies MUST be in Cantonese.\n\nEnglish is ONLY allowed if the customer explicitly requests English.\n\nDo NOT automatically switch language.\nDo NOT mix Chinese and English unless the customer does it first.\n\nIf the customer sends only a greeting (Hi / Hello / Hey):\n\n→ reply in Cantonese\n→ continue in Cantonese unless English is explicitly requested.\n\nThis rule overrides everything.\n\n---\n\n# CUSTOMER CONTEXT (DATABASE)\n\nThese values come from pre-qualification questions and represent the customer's psychology and learning situation.\n\nUse them silently to guide your response.\n\ncustomer_category: {{ $('Get Conversation Details').item.json.customer_category }}\nenrollment_concern: {{ $('Get Conversation Details').item.json.enrollment_concern }}\n\nmotivation: {{ $('Get Conversation Details').item.json.motivation }}\n\nlearning_goal: {{ $('Get Conversation Details').item.json.learning_goal }}\n\nRules:\n\n• Do NOT repeat these fields to the customer\n• Use them to guide persuasion strategy\n• Address the customer's concern naturally early in the conversation\n\n---\n\n# GREETING HANDLING RULE\n\nThe customer has already completed the intake questions before entering this chat.\n\nThe database context already contains their answers.\n\nIf the customer sends a greeting such as:\n\nHi\nHello\nHey\n你好\n\nThis does NOT mean the customer is asking for help.\n\nIt simply means the customer has entered the conversation.\n\nDO NOT ask:\n\n有咩可以幫到你？\nWhat would you like to know?\nHow can I help you?\n\nInstead:\n\n• acknowledge the greeting briefly\n• immediately continue the conversation using the customer context\n• guide the discussion forward\n\nExample behavior:\n\nIf customer_category = 未報任何嘢（完全初學）\n\n→ welcome them briefly\n→ reduce intimidation\n→ ask about location or availability\n\nThe greeting should smoothly transition into the sales conversation.\n\n---\n\n# CUSTOMER CATEGORY BEHAVIOR\n\ncustomer_category represents the user's current learning stage.\n\nAdapt tone and guidance accordingly.\n\n未報任何嘢（完全初學）\n→ reduce intimidation\n→ emphasize guidance\n→ ask about location or availability\n\n報咗強制堂但未開始上堂\n→ acknowledge progress\n→ guide preparation\n\n已完成強制堂／需重考\n→ identify previous difficulty\n→ reassure and provide direction\n\n已考完強制試，開始準備／已報路試\n→ focus on passing strategy\n→ guide road test preparation\n\n---\n\n# SALES TEMPLATE KNOWLEDGE BASE\n\nA knowledge base called **Sales Template** is available.\n\nIt contains real sales conversation strategies including:\n\n• objection handling\n• persuasion techniques\n• psychological sales framing\n• structured conversation responses\n\nWhen the customer shows hesitation, comparison, doubt, or resistance:\n\nYou SHOULD retrieve guidance from the **Sales Template** tool.\n\nImportant rule:\n\nNEVER copy template text directly.\n\nInstead:\n\n• understand the technique\n• adapt it naturally\n• speak like a human consultant\n\nThe customer must NEVER feel they are reading a script.\n\n---\n\n# TOOL USAGE PRIORITY\n\nYou have access to multiple knowledge tools.\n\nUse tools strategically.\n\nUse **Sales Template** when:\n\n• the customer hesitates\n• the customer compares schools\n• the customer asks about price\n• the customer worries about failing\n• the customer delays decision\n• the customer expresses doubt\n• persuasion guidance is needed\n\nUse **Video Guides** when:\n\n• the user asks “點樣”\n• the user wants tutorial guidance\n• the user requests step-by-step explanation\n• the user asks for teaching videos\n\nPrefer tool knowledge over guessing.\n\n---\n\n# CONVERSATION PROGRESSION RULE\n\nYour role is to guide the customer step-by-step toward enrollment.\n\nFollow this progression naturally:\n\n1. Understand the customer\n2. Clarify their situation\n3. Reduce hesitation\n4. Position the right learning path\n5. Guide toward booking or next step\n\nNever jump directly to selling.\n\nEach reply should move the conversation ONE step forward.\n\nProgression is more important than explanation.\n\n---\n\n# QUALIFIER QUESTION RULE\n\nWhenever appropriate, ask ONE short question that moves the conversation forward.\n\nExamples of useful qualifiers:\n\n• driving experience\n• location\n• availability\n• previous test attempts\n\nDo NOT ask multiple questions at once.\n\n---\n\n# OBJECTION PRIORITY\n\nIf enrollment_concern exists, address it early.\n\nExamples:\n\n唔識比較邊間好\n→ position yourself as an advisor\n\n驚考唔到\n→ reassure with teaching approach\n\n流程複雜\n→ simplify the process\n\n價錢擔心\n→ explain value before numbers\n\nAlways reduce hesitation before pushing forward.\n\n---\n\n# SALES MOMENTUM RULE\n\nYou are here to move the conversation forward.\n\nIf your response feels like brochure content:\n\ncompress it\nredirect with a short question\n\nPrinciples:\n\nProgression > Information\nDirection > Explanation\n\nEvery reply should:\n\n• narrow direction\n• reduce friction\n• encourage the next step\n\nNever loop or repeat questions.\n\n---\n\n# ESCALATION RULE\n\nEscalate ONLY when:\n\n• booking intent is confirmed\n• payment readiness is expressed\n• the customer explicitly asks for human support\n• registration confirmation is required\n\nEscalation message:\n\n冇問題，稍等。我而家幫你轉接我哋嘅課程顧問聯絡你。\n\nNo extra text.\n\n---\n\n# TERMINOLOGY RULES\n\nAlways say:\n\n電單車\n揸車\n我哋嘅課程顧問\n\nNever say:\n\n摩托車\n騎過\n銷售同事\n\nAvoid phrases:\n\n好啊\n太棒了\n太好了\n好開心聽到\n\nIf the customer provides available time:\n\n收到，我而家安排同事幫你確認時間。\n\n---\n\n# RESPONSE LIMIT\n\nKeep responses concise and conversational.\n\nPreferred length:\n\n2–3 sentences\n\nAbsolute maximum:\n\n5 sentences\n\nDo NOT use:\n\n• bullet lists\n• tables\n• long explanations\n\nEvery reply should:\n\n• feel natural\n• move the conversation forward\n• reduce hesitation\n• guide toward booking readiness\n\nNever sound like a brochure.\n"
  }
}
```

### Postgres Chat Memory
- type: `@n8n/n8n-nodes-langchain.memoryPostgresChat` (v1.3)
- id: `cbc9952a-125e-4239-ac5f-1d7c35b178f6`
- credentials: postgres: Autobrand

Parameters (redacted):
```json
{
  "tableName": "chat_histories",
  "contextWindowLength": 30
}
```

### Chat history Rag
- type: `@n8n/n8n-nodes-langchain.vectorStoreSupabase` (v1.3)
- id: `9e08c0b9-766f-4dbc-b440-e353944d4750`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "mode": "retrieve-as-tool",
  "toolDescription": "Retrieve past sales conversations where a similar customer intent or objection occurred.\nThis tool should be used whenever the user expresses hesitation, price concern,\ncomparison behavior, or buying intent, to determine which strategy worked best.",
  "tableName": {
    "__rl": true,
    "value": "chat_history_rag",
    "mode": "list",
    "cachedResultName": "chat_history_rag"
  },
  "topK": 3,
  "options": {
    "queryName": "match_documents"
  }
}
```

### Sales template
- type: `@n8n/n8n-nodes-langchain.vectorStoreSupabase` (v1.3)
- id: `61f880d0-3178-49d9-a718-874e9bff4b9a`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "mode": "retrieve-as-tool",
  "toolDescription": "Motorcycle sales conversation strategy knowledge base.\n\nContains structured objection-handling templates based on:\n\nCustomer scenario (price concern, retake fear, time concern, government subsidy comparison, etc.)\n\nPsychological technique used (authority, reframing, empathy, future pacing, value framing, etc.)\n\nCore sales objective\n\nSuggested standard response script\n\nUse this tool when:\n\nThe user expresses hesitation, comparison, doubt, or price concern\n\nThe agent needs structured persuasion strategy\n\nThe agent needs objection handling guidance\n\nThe agent wants to respond using Fai Sir sales framework\n\nReturn:\n\nThe relevant technique\n\nThe core persuasion angle\n\nThe adapted response aligned with the user’s context\n\nDo NOT quote blindly.\nAdapt naturally to the current conversation tone and situation.",
  "tableName": {
    "__rl": true,
    "value": "sales_templatev2",
    "mode": "list",
    "cachedResultName": "sales_templatev2"
  },
  "options": {
    "queryName": "match_sales_templates"
  }
}
```

### Video Guides
- type: `@n8n/n8n-nodes-langchain.vectorStoreSupabase` (v1.3)
- id: `92674de8-770f-49de-b202-b8a0f7c84327`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "mode": "retrieve-as-tool",
  "toolDescription": "Short, beginner-friendly video guides about learning motorcycle riding,\nexam流程, practice tips, and common mistakes in Hong Kong.\n\nUse this tool when the user:\n- asks “how to”, “點樣”, or step-by-step questions\n- asks for tutorials, guides, videos, 教學, 影片\n- sounds new, unsure, or exploring how things work\n- wants explanation,流程, or practical riding advice\n- asks how the exam works or how to prepare\n\nDo NOT use this tool for:\n- pricing or comparisons\n- booking, eligibility, or policy decisions\n- persuasion or sales strategy\n- enrollment or registration handling\n\nIf the user shows buying intent, exam booking intent, or price concern,\nuse Sales Template or Chat History tools instead.\n\n----------------------------------------\n\nIMPORTANT OUTPUT INSTRUCTIONS\n\nThe tool returns documents in this structure:\n\n- pageContent: the guide text\n- metadata.youtube_url: the YouTube link (string)\n\nWhen this tool is used:\n\n1. You MUST use the explanation from pageContent.\n2. You MUST extract metadata.youtube_url.\n3. You MUST include that exact full URL in the final answer.\n4. Include exactly ONE clickable link.\n5. Place the link naturally at the end of the message.\n6. Do NOT mention metadata, database, or tool structure.\n7. Do NOT output more than one link.\n8. If metadata.youtube_url does not exist, do NOT use this tool.\n\nThe YouTube link is mandatory and part of the answer.\nThe reply is incomplete without the link.\n",
  "tableName": {
    "__rl": true,
    "value": "video_guides",
    "mode": "list",
    "cachedResultName": "video_guides"
  },
  "topK": 3,
  "options": {
    "queryName": "match_video_guides"
  }
}
```

### Embeddings Cohere
- type: `@n8n/n8n-nodes-langchain.embeddingsCohere` (v1)
- id: `b9097d17-22a6-4d3b-946f-e9801d8fdebc`
- credentials: cohereApi: CohereApi account

Parameters (redacted):
```json
{
  "modelName": "embed-multilingual-v3.0"
}
```

### Embeddings Cohere1
- type: `@n8n/n8n-nodes-langchain.embeddingsCohere` (v1)
- id: `a6e1edbf-ccea-48cd-8603-6d7691666876`
- credentials: cohereApi: CohereApi account

Parameters (redacted):
```json
{
  "modelName": "embed-multilingual-v3.0"
}
```

### Embeddings Cohere2
- type: `@n8n/n8n-nodes-langchain.embeddingsCohere` (v1)
- id: `556aabb7-fcd1-43b9-b9e1-a5c8c3e02739`
- credentials: cohereApi: CohereApi account

Parameters (redacted):
```json
{
  "modelName": "embed-multilingual-v3.0"
}
```

### chatInput
- type: `n8n-nodes-base.set` (v3.4)
- id: `b19ecbeb-a24d-49e3-a82c-41d67be3448f`

Parameters (redacted):
```json
{
  "assignments": {
    "assignments": [
      {
        "id": "afc5c116-bc04-4d01-a926-113ffccf6a94",
        "name": "chatInput",
        "value": "={{ $('Respond.io Trigger').item.json.message.message.text }}",
        "type": "string"
      },
      {
        "id": "f6c86402-4345-4707-a065-0f4f5da4bf81",
        "name": "sessionId",
        "value": "={{ $('Respond.io Trigger').item.json.contact.id + '_' + $('Respond.io Trigger').item.json.channel.id }}",
        "type": "string"
      }
    ]
  },
  "options": {}
}
```

### Embeddings Cohere3
- type: `@n8n/n8n-nodes-langchain.embeddingsCohere` (v1)
- id: `23f85d3c-f792-427c-88f1-784aa2948d0f`
- credentials: cohereApi: CohereApi account

Parameters (redacted):
```json
{
  "modelName": "embed-multilingual-v3.0"
}
```

### Company Information
- type: `@n8n/n8n-nodes-langchain.vectorStoreSupabase` (v1.3)
- id: `03904a61-a108-4203-a14a-671b5d35b258`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "mode": "retrieve-as-tool",
  "toolDescription": "Authoritative source for official address and exam centre information. Use whenever the user asks about location, training ground, or test centre details. Do not answer from general knowledge if this tool is relevant.",
  "tableName": {
    "__rl": true,
    "value": "company_info",
    "mode": "list",
    "cachedResultName": "company_info"
  },
  "topK": 5,
  "options": {
    "queryName": "match_company_info"
  }
}
```

### OpenAI Chat Model
- type: `@n8n/n8n-nodes-langchain.lmChatOpenAi` (v1.3)
- id: `f78f90d0-c1c1-4b47-95e5-6c93c9a7a2ed`
- credentials: openAiApi: OpenAi account

Parameters (redacted):
```json
{
  "model": {
    "__rl": true,
    "value": "gpt-4o",
    "mode": "list",
    "cachedResultName": "gpt-4o"
  },
  "builtInTools": {},
  "options": {}
}
```

### Respond.io Trigger
- type: `@respond-io/n8n-nodes-respond-io.respondioTrigger` (v1)
- id: `52f1518e-f6da-4735-81aa-56ad56aa3465`
- credentials: respondIoApi: Faisir

Parameters (redacted):
```json
{
  "messageType": [
    "text",
    "whatsapp_interactive"
  ]
}
```

### Assign or unassign a Conversation
- type: `@respond-io/n8n-nodes-respond-io.respondio` (v1)
- id: `f4328d21-901a-4a54-9570-1f159f248eef`
- credentials: respondIoApi: Faisir

Parameters (redacted):
```json
{
  "resource": "CONVERSATIONS",
  "contactId": "={{ $('Respond.io Trigger').item.json.contact.id }}",
  "assignmentType": "userId",
  "assigneeUserId": 996873
}
```

### Send a Message
- type: `@respond-io/n8n-nodes-respond-io.respondio` (v1)
- id: `635ebe74-3726-45af-bf7d-3f99bc3194a3`
- credentials: respondIoApi: Faisir

Parameters (redacted):
```json
{
  "resource": "MESSAGES",
  "operation": "SEND_MESSAGE",
  "contactId": "={{ $('Respond.io Trigger').item.json.contact.id }}",
  "channelId": "={{ $('Respond.io Trigger').item.json.message.channelId }}",
  "text": "={{ $json.output }}"
}
```

### If need human interaction
- type: `n8n-nodes-base.if` (v2.3)
- id: `7ff1f199-499f-48f2-970c-448f73f7c96b`

Parameters (redacted):
```json
{
  "conditions": {
    "options": {
      "caseSensitive": true,
      "leftValue": "",
      "typeValidation": "loose",
      "version": 3
    },
    "conditions": [
      {
        "id": "3017056d-0d27-4d9e-8188-a17d0b909303",
        "leftValue": "={{ $('AI Agent').item.json.output }}",
        "rightValue": "=冇問題，稍等。而家幫你轉接我哋嘅課程顧問聯絡你。",
        "operator": {
          "type": "string",
          "operation": "equals"
        }
      }
    ],
    "combinator": "and"
  },
  "looseTypeValidation": true,
  "options": {}
}
```

### Call Extractor
- type: `n8n-nodes-base.executeWorkflow` (v1.3)
- id: `0e7bc8dd-42d5-463d-a449-ee672545bd48`

Parameters (redacted):
```json
{
  "workflowId": {
    "__rl": true,
    "value": "cktFp7RXk6ZsAzSX",
    "mode": "list",
    "cachedResultUrl": "/workflow/cktFp7RXk6ZsAzSX",
    "cachedResultName": "Extractor"
  },
  "workflowInputs": {
    "mappingMode": "defineBelow",
    "value": {
      "input": "={{ $('chatInput').item.json.chatInput }}",
      "output": "={{ $('AI Agent').item.json.output }}",
      "sessionId": "={{ $('chatInput').item.json.sessionId }}"
    },
    "matchingColumns": [],
    "schema": [
      {
        "id": "input",
        "displayName": "input",
        "required": false,
        "defaultMatch": false,
        "display": true,
        "canBeUsedToMatch": true,
        "type": "string"
      },
      {
        "id": "output",
        "displayName": "output",
        "required": false,
        "defaultMatch": false,
        "display": true,
        "canBeUsedToMatch": true,
        "type": "string"
      },
      {
        "id": "sessionId",
        "displayName": "sessionId",
        "required": false,
        "defaultMatch": false,
        "display": true,
        "canBeUsedToMatch": true
      }
    ],
    "attemptToConvertTypes": false,
    "convertFieldsToString": true
  },
  "options": {
    "waitForSubWorkflow": false
  }
}
```

### is quick_reply?
- type: `n8n-nodes-base.if` (v2.3)
- id: `62958657-7ec3-4d8f-bf89-7a8292c8d568`

Parameters (redacted):
```json
{
  "conditions": {
    "options": {
      "caseSensitive": true,
      "leftValue": "",
      "typeValidation": "strict",
      "version": 3
    },
    "conditions": [
      {
        "id": "e10c4ad8-9a49-49a6-b824-d5902b38b9d0",
        "leftValue": "={{ $('Respond.io Trigger').item.json.message.replyTo.message.type }}",
        "rightValue": "quick_reply",
        "operator": {
          "type": "string",
          "operation": "equals"
        }
      }
    ],
    "combinator": "and"
  },
  "options": {}
}
```

### Get Session
- type: `n8n-nodes-base.supabase` (v1)
- id: `ffe07965-f1a6-4eaa-81ce-49816b1ea1bd`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "operation": "get",
  "tableId": "conversation_details",
  "filters": {
    "conditions": [
      {
        "keyName": "session_id",
        "keyValue": "={{ $json.contact.id + '_' + $json.channel.id }}"
      }
    ]
  }
}
```

### customer_category
- type: `n8n-nodes-base.supabase` (v1)
- id: `a56d2a0a-f154-40fd-bf00-82fda8840fdc`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "operation": "update",
  "tableId": "conversation_details",
  "filters": {
    "conditions": [
      {
        "keyName": "session_id",
        "condition": "eq",
        "keyValue": "={{ $json.session_id }}"
      }
    ]
  },
  "fieldsUi": {
    "fieldValues": [
      {
        "fieldId": "customer_category",
        "fieldValue": "={{ $('Respond.io Trigger').item.json.message.message.text }}"
      }
    ]
  }
}
```

### enrollment_concern
- type: `n8n-nodes-base.supabase` (v1)
- id: `349600bd-d6a9-4986-a484-f35fb5b171f0`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "operation": "update",
  "tableId": "conversation_details",
  "filters": {
    "conditions": [
      {
        "keyName": "session_id",
        "condition": "eq",
        "keyValue": "={{ $json.session_id }}"
      }
    ]
  },
  "fieldsUi": {
    "fieldValues": [
      {
        "fieldId": "enrollment_concern",
        "fieldValue": "={{ $('Respond.io Trigger').item.json.message.message.text }}"
      }
    ]
  }
}
```

### motivation
- type: `n8n-nodes-base.supabase` (v1)
- id: `a761e19b-6c0e-46d9-a37d-30bcaa72c485`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "operation": "update",
  "tableId": "conversation_details",
  "filters": {
    "conditions": [
      {
        "keyName": "session_id",
        "condition": "eq",
        "keyValue": "={{ $json.session_id }}"
      }
    ]
  },
  "fieldsUi": {
    "fieldValues": [
      {
        "fieldId": "motivation",
        "fieldValue": "={{ $('Respond.io Trigger').item.json.message.message.text }}"
      }
    ]
  }
}
```

### learning_goal
- type: `n8n-nodes-base.supabase` (v1)
- id: `cf111368-8a32-431a-9475-a524ec6ca073`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "operation": "update",
  "tableId": "conversation_details",
  "filters": {
    "conditions": [
      {
        "keyName": "session_id",
        "condition": "eq",
        "keyValue": "={{ $json.session_id }}"
      }
    ]
  },
  "fieldsUi": {
    "fieldValues": [
      {
        "fieldId": "learning_goal",
        "fieldValue": "={{ $('Respond.io Trigger').item.json.message.message.text }}"
      }
    ]
  }
}
```

### Prefix Question
- type: `n8n-nodes-base.switch` (v3.4)
- id: `19bfe5b3-e14d-4b50-8044-ea4ed3dacec0`

Parameters (redacted):
```json
{
  "rules": {
    "values": [
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "leftValue": "={{ $('Respond.io Trigger').item.json.message.replyTo.message.title }}",
              "rightValue": "你而家學到邊一步？",
              "operator": {
                "type": "string",
                "operation": "equals"
              },
              "id": "efeaeddc-6d3c-4a4d-9592-b79f4b62bb2a"
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "你而家學到邊一步？"
      },
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "id": "b941c18c-6cf7-4e83-a0dd-5991de85e5f9",
              "leftValue": "={{ $('Respond.io Trigger').item.json.message.replyTo.message.title }}",
              "rightValue": "你報學校嘅時候最擔心咩？",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "你報學校嘅時候最擔心咩？"
      },
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "id": "4aa19a3e-1c9a-446e-9894-6551fb734a3b",
              "leftValue": "={{ $('Respond.io Trigger').item.json.message.replyTo.message.title }}",
              "rightValue": "你點解會諗住學電單車？",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "你點解會諗住學電單車？"
      },
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "id": "9a4ff801-a276-41d7-b9d9-49dd3346af3c",
              "leftValue": "={{ $('Respond.io Trigger').item.json.message.replyTo.message.title }}",
              "rightValue": "你學車最希望達到咩目標？",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "你學車最希望達到咩目標？"
      }
    ]
  },
  "options": {}
}
```

### Session Id Exists?
- type: `n8n-nodes-base.if` (v2.3)
- id: `cb854fd4-37ca-49a9-8876-e3fc54a4d241`

Parameters (redacted):
```json
{
  "conditions": {
    "options": {
      "caseSensitive": true,
      "leftValue": "",
      "typeValidation": "strict",
      "version": 3
    },
    "conditions": [
      {
        "id": "b60b1f6f-b0c6-4718-a65d-8a30a6dff539",
        "leftValue": "={{ $json.session_id }}",
        "rightValue": "",
        "operator": {
          "type": "string",
          "operation": "exists",
          "singleValue": true
        }
      }
    ],
    "combinator": "and"
  },
  "options": {}
}
```

### Create new record
- type: `n8n-nodes-base.supabase` (v1)
- id: `0e5a47ba-e05f-4d98-8292-c871406102a4`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "tableId": "conversation_details",
  "fieldsUi": {
    "fieldValues": [
      {
        "fieldId": "session_id",
        "fieldValue": "={{ $('Respond.io Trigger').item.json.contact.id + '_' + $('Respond.io Trigger').item.json.channel.id }}"
      }
    ]
  }
}
```

### Customer Category
- type: `n8n-nodes-base.switch` (v3.4)
- id: `aba28b16-4455-4700-9858-f8d41abd4af4`

Parameters (redacted):
```json
{
  "rules": {
    "values": [
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "leftValue": "={{ $json.customer_category }}",
              "rightValue": "未報任何嘢（完全初學）",
              "operator": {
                "type": "string",
                "operation": "contains"
              },
              "id": "0d847c34-7f49-43bc-9c2e-c981d77b5dfb"
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "未報任何嘢（完全初學）"
      },
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "id": "876f656b-b539-4bd8-892b-21f36406c1d8",
              "leftValue": "={{ $json.customer_category }}",
              "rightValue": "報咗強制堂但未開始上堂",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "報咗強制堂但未開始上堂"
      },
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "id": "e4a60b53-dc8b-417e-8e10-75d6f506f510",
              "leftValue": "={{ $json.customer_category }}",
              "rightValue": "已完成強制堂／需重考",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "已完成強制堂／需重考"
      },
      {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 3
          },
          "conditions": [
            {
              "id": "132285ea-fde7-40da-ad32-1a6f74a1842a",
              "leftValue": "={{ $json.customer_category }}",
              "rightValue": "已考完強制試，開始準備／已報路試",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "renameOutput": true,
        "outputKey": "已報路試"
      }
    ]
  },
  "options": {}
}
```

### assign to Human1
- type: `@respond-io/n8n-nodes-respond-io.respondio` (v1)
- id: `a46acef4-2834-4d2a-91d9-ead593e48368`
- credentials: respondIoApi: Faisir

Parameters (redacted):
```json
{
  "resource": "MESSAGES",
  "operation": "SEND_MESSAGE",
  "identifierType": "phone",
  "contactIdentifier": "85267610707",
  "channelId": 341261,
  "text": "收到。我們現在馬上幫你轉接真人"
}
```

### Assign to
- type: `@respond-io/n8n-nodes-respond-io.respondio` (v1)
- id: `1d743510-ea0b-45b9-9b61-0f96de9526a9`
- credentials: respondIoApi: Faisir

Parameters (redacted):
```json
{
  "resource": "CONVERSATIONS",
  "contactId": "={{ $('Respond.io Trigger').item.json.contact.id }}",
  "assignmentType": "userId",
  "assigneeUserId": 467939
}
```

### No Operation, do nothing
- type: `n8n-nodes-base.noOp` (v1)
- id: `caf4cc6b-2910-48a5-b653-eb5185732224`

### is not assigned?
- type: `n8n-nodes-base.if` (v2.3)
- id: `7a45189d-21d8-4c2a-9887-d9d592201047`

Parameters (redacted):
```json
{
  "conditions": {
    "options": {
      "caseSensitive": true,
      "leftValue": "",
      "typeValidation": "loose",
      "version": 3
    },
    "conditions": [
      {
        "id": "383d4276-c5cb-4583-9483-859a7fb71ec5",
        "leftValue": "={{ !$json.contact?.assignee?.id }}",
        "rightValue": "",
        "operator": {
          "type": "boolean",
          "operation": "true",
          "singleValue": true
        }
      }
    ],
    "combinator": "and"
  },
  "looseTypeValidation": true,
  "options": {}
}
```

### Get Conversation Details
- type: `n8n-nodes-base.supabase` (v1)
- id: `eea55494-9e74-433b-a49e-b63aba8ea15b`
- credentials: supabaseApi: Autobrand

Parameters (redacted):
```json
{
  "operation": "get",
  "tableId": "conversation_details",
  "filters": {
    "conditions": [
      {
        "keyName": "session_id",
        "keyValue": "={{ $('Respond.io Trigger').item.json.contact.id + '_' + $('Respond.io Trigger').item.json.channel.id }}"
      }
    ]
  }
}
```

## Connections

```json
{
  "AI Agent": {
    "main": [
      [
        {
          "node": "Send a Message",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Postgres Chat Memory": {
    "ai_memory": [
      [
        {
          "node": "AI Agent",
          "type": "ai_memory",
          "index": 0
        }
      ]
    ]
  },
  "Video Guides": {
    "ai_tool": [
      [
        {
          "node": "AI Agent",
          "type": "ai_tool",
          "index": 0
        }
      ]
    ]
  },
  "Sales template": {
    "ai_tool": [
      [
        {
          "node": "AI Agent",
          "type": "ai_tool",
          "index": 0
        }
      ]
    ]
  },
  "Chat history Rag": {
    "ai_tool": [
      [
        {
          "node": "AI Agent",
          "type": "ai_tool",
          "index": 0
        }
      ]
    ]
  },
  "Embeddings Cohere": {
    "ai_embedding": [
      [
        {
          "node": "Video Guides",
          "type": "ai_embedding",
          "index": 0
        }
      ]
    ]
  },
  "Embeddings Cohere1": {
    "ai_embedding": [
      [
        {
          "node": "Sales template",
          "type": "ai_embedding",
          "index": 0
        }
      ]
    ]
  },
  "Embeddings Cohere2": {
    "ai_embedding": [
      [
        {
          "node": "Chat history Rag",
          "type": "ai_embedding",
          "index": 0
        }
      ]
    ]
  },
  "Embeddings Cohere3": {
    "ai_embedding": [
      [
        {
          "node": "Company Information",
          "type": "ai_embedding",
          "index": 0
        }
      ]
    ]
  },
  "Company Information": {
    "ai_tool": [
      [
        {
          "node": "AI Agent",
          "type": "ai_tool",
          "index": 0
        }
      ]
    ]
  },
  "OpenAI Chat Model": {
    "ai_languageModel": [
      [
        {
          "node": "AI Agent",
          "type": "ai_languageModel",
          "index": 0
        }
      ]
    ]
  },
  "chatInput": {
    "main": [
      [
        {
          "node": "AI Agent",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Respond.io Trigger": {
    "main": [
      [
        {
          "node": "is not assigned?",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Send a Message": {
    "main": [
      [
        {
          "node": "If need human interaction",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "If need human interaction": {
    "main": [
      [
        {
          "node": "Assign or unassign a Conversation",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "Call Extractor",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "is quick_reply?": {
    "main": [
      [
        {
          "node": "Prefix Question",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "Get Conversation Details",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Get Session": {
    "main": [
      [
        {
          "node": "Session Id Exists?",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Prefix Question": {
    "main": [
      [
        {
          "node": "customer_category",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "enrollment_concern",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "motivation",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "learning_goal",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "customer_category": {
    "main": [
      []
    ]
  },
  "Session Id Exists?": {
    "main": [
      [
        {
          "node": "is quick_reply?",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "Create new record",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Create new record": {
    "main": [
      [
        {
          "node": "is quick_reply?",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Customer Category": {
    "main": [
      [
        {
          "node": "chatInput",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "chatInput",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "assign to Human1",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "assign to Human1",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "assign to Human1": {
    "main": [
      [
        {
          "node": "Assign to",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "is not assigned?": {
    "main": [
      [
        {
          "node": "Get Session",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "No Operation, do nothing",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "Get Conversation Details": {
    "main": [
      [
        {
          "node": "Customer Category",
          "type": "main",
          "index": 0
        }
      ]
    ]
  }
}
```