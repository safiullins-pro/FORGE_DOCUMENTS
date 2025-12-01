# Lovable AI Gateway - Интеграция FORGE

## 🏗️ Архитектура

```
User ← → Lovable Editor (IDE)
    ↓
Генерация кода (React 18.3 + TS + Tailwind)
    ↓
Backend Functions (Deno Edge)
    ↓
Supabase (DB + Auth + Storage)
    ↓
Lovable AI Gateway → Gemini 2.5 Flash / Sonar
```

## 🔌 Backend Integration (Edge Function)

### Supabase Edge Function
**File:** `supabase/functions/ai-chat/index.ts`

```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";

const LOVABLE_API_KEY = Deno.env.get("LOVABLE_API_KEY");

serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response(null, {
      headers: {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "POST",
      },
    });
  }

  try {
    const { message, conversationId, mode = "chat" } = await req.json();

    // 📡 Запрос к Lovable AI Gateway
    const response = await fetch(
      "https://ai.gateway.lovable.dev/v1/chat/completions",
      {
        method: "POST",
        headers: {
          Authorization: `Bearer ${LOVABLE_API_KEY}`,
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          model: "google/gemini-2.5-flash", // ИЛИ sonar-pro
          messages: [
            {
              role: "system",
              content: "You are a helpful assistant integrated into FORGE.",
            },
            { role: "user", content: message },
          ],
          stream: true,
        }),
      }
    );

    if (!response.ok) {
      if (response.status === 429) throw new Error("Rate limit exceeded");
      if (response.status === 402) throw new Error("Payment required");
      throw new Error(`API error: ${response.status}`);
    }

    // 🔄 Streaming response
    return new Response(response.body, {
      headers: {
        "Content-Type": "text/event-stream",
        "Access-Control-Allow-Origin": "*",
      },
    });
  } catch (error) {
    return new Response(
      JSON.stringify({ error: (error as Error).message }),
      {
        status: 500,
        headers: { "Content-Type": "application/json" },
      }
    );
  }
});
```

## 🎨 Frontend Component (React)

### AI Chat Component
```typescript
// src/components/AIChat.tsx
import { useEffect, useState, useRef } from "react";
import { useAuth } from "@/contexts/AuthContext";
import { Card } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { Loader2, Send } from "lucide-react";

interface Message {
  role: "user" | "assistant";
  content: string;
}

export const AIChat = () => {
  const { user } = useAuth();
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const scrollRef = useRef<HTMLDivElement>(null);

  const sendMessage = async () => {
    if (!input.trim() || loading) return;

    const userMessage = input;
    setInput("");
    setLoading(true);
    setMessages((p) => [...p, { role: "user", content: userMessage }]);

    try {
      const CHAT_URL = `${import.meta.env.VITE_SUPABASE_URL}/functions/v1/ai-chat`;
      
      const response = await fetch(CHAT_URL, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          Authorization: `Bearer ${import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY}`,
        },
        body: JSON.stringify({
          conversationId: user?.id,
          message: userMessage,
        }),
      });

      if (!response.ok) {
        if (response.status === 429) {
          throw new Error("Rate limit. Подождите минуту.");
        }
        throw new Error(`Ошибка: ${response.statusText}`);
      }

      const reader = response.body?.getReader();
      const decoder = new TextDecoder();
      let assistantMessage = "";

      // 🔄 Streaming
      while (reader) {
        const { done, value } = await reader.read();
        if (done) break;

        const chunk = decoder.decode(value, { stream: true });
        const lines = chunk.split("\n");

        for (const line of lines) {
          if (!line.startsWith("data: ")) continue;
          const json = JSON.parse(line.slice(6));

          if (json.choices?.[0]?.delta?.content) {
            assistantMessage += json.choices[0].delta.content;
            setMessages((p) => {
              const newMsgs = [...p];
              if (newMsgs[newMsgs.length - 1].role === "assistant") {
                newMsgs[newMsgs.length - 1].content = assistantMessage;
              } else {
                newMsgs.push({ role: "assistant", content: assistantMessage });
              }
              return newMsgs;
            });
          }
        }
      }
    } catch (error) {
      console.error("Chat error:", error);
    } finally {
      setLoading(false);
      scrollRef.current?.scrollIntoView({ behavior: "smooth" });
    }
  };

  return (
    <Card className="flex flex-col h-full">
      <div className="flex-1 overflow-y-auto p-6 space-y-4">
        {messages.map((msg, i) => (
          <div key={i} className={`flex ${msg.role === "user" ? "justify-end" : ""}`}>
            <div
              className={`max-w-md rounded-lg px-4 py-2 ${
                msg.role === "user"
                  ? "bg-primary text-white"
                  : "bg-secondary text-secondary-foreground"
              }`}
            >
              {msg.content}
            </div>
          </div>
        ))}
        {loading && (
          <div className="flex gap-2 items-center">
            <Loader2 className="w-4 h-4 animate-spin" />
            <span>Thinking...</span>
          </div>
        )}
        <div ref={scrollRef} />
      </div>

      <div className="border-t p-4 flex gap-2">
        <Input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === "Enter" && sendMessage()}
          placeholder="Ask me anything..."
          disabled={loading}
        />
        <Button
          onClick={sendMessage}
          disabled={loading || !input.trim()}
          size="icon"
        >
          {loading ? <Loader2 className="animate-spin" /> : <Send />}
        </Button>
      </div>
    </Card>
  );
};
```

## 🔐 Environment Variables

```env
# Lovable
LOVABLE_API_KEY=your_lovable_api_key

# Supabase
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_anon_key
```

## 🚀 Deployment

### 1. Deploy Edge Function
```bash
supabase functions deploy ai-chat
```

### 2. Set Secrets
```bash
supabase secrets set LOVABLE_API_KEY=your_key
```

### 3. Test
```bash
curl -X POST https://your-project.supabase.co/functions/v1/ai-chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello!"}'
```

## 💡 Best Practices

1. **Rate Limiting:** Implement client-side throttling
2. **Error Handling:** Graceful degradation при 429/402
3. **Streaming:** Используйте SSE для real-time ответов
4. **Caching:** Кэшируйте частые запросы
5. **Monitoring:** Отслеживайте usage через Supabase Dashboard

---

**Источник:** FORGE Team + Lovable Docs  
**Дата:** 2025-11-24  
**Статус:** ✅ Production Ready
