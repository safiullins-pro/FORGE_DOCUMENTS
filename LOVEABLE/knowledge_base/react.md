# React 18 @ Lovable

## ЧТО:
JavaScript library для building UIs with components. 18.3 is current stable.

## WHY React @ Lovable:

### Преимущества:
- ✅ Component-based (reusable)
- ✅ Virtual DOM (performance)
- ✅ Strong ecosystem (Next.js, Remix, etc)
- ✅ Developer experience (hot reload, DevTools)
- ✅ Large community (lots of libraries)
- ✅ Lovable native support (built for React)

### CONSTRAINTS at Lovable:
- React 18.3 (fixed version)
- TypeScript (strict mode required)
- Tailwind CSS (styling only)
- shadcn/ui (component library)
- Vite (build tool)
- No external state management (Context API + hooks)

## Component Structure (SRP):

```
src/
├─ components/
│  ├─ ui/
│  │  ├─ Button.tsx (Button component only)
│  │  ├─ Input.tsx (Input component only)
│  │  ├─ Card.tsx (Card component only)
│  │  └─ Modal.tsx (Modal component only)
│  ├─ features/
│  │  ├─ ProductCard.tsx (Product display)
│  │  ├─ CartItem.tsx (Cart item)
│  │  └─ CheckoutForm.tsx (Checkout)
│  └─ layout/
│     ├─ Header.tsx (Header)
│     ├─ Footer.tsx (Footer)
│     └─ Sidebar.tsx (Sidebar)
├─ pages/
│  ├─ index.tsx (Home)
│  ├─ products.tsx (Products list)
│  ├─ cart.tsx (Shopping cart)
│  └─ checkout.tsx (Checkout)
├─ hooks/
│  ├─ useCart.ts (Cart logic)
│  ├─ useAuth.ts (Auth logic)
│  └─ useFetch.ts (Data fetching)
├─ contexts/
│  ├─ CartContext.tsx (Cart state)
│  ├─ UserContext.tsx (User state)
│  └─ ThemeContext.tsx (Theme state)
└─ lib/
   ├─ api.ts (API calls)
   ├─ utils.ts (Utilities)
   └─ constants.ts (Constants)
```


## React Patterns:

### 1. Functional Components with Hooks ✅

```typescript
// ✅ CORRECT: Functional component with hooks
export function ProductCard({ id, name, price }) {
  const [quantity, setQuantity] = useState(1);
  const [isLoading, setIsLoading] = useState(false);
  
  useEffect(() => {
    // Side effects here
  }, [id]);
  
  return (
    <div>
      <h2>{name}</h2>
      <p>${price}</p>
      <Button onClick={() => setQuantity(q => q + 1)}>
        Add to Cart
      </Button>
    </div>
  );
}

// ❌ WRONG: Class component (outdated)
class ProductCard extends React.Component {
  // Don't do this
}
```

### 2. TypeScript Props Pattern ✅

```typescript
// ✅ CORRECT: Typed props interface
interface ProductCardProps {
  id: string;
  name: string;
  price: number;
  onAddToCart?: (id: string) => void;
  isAvailable?: boolean;
}

export function ProductCard({
  id,
  name,
  price,
  onAddToCart,
  isAvailable = true
}: ProductCardProps) {
  // Component code
}

// ❌ WRONG: No types
export function ProductCard(props: any) {
  // This loses type safety
}
```

### 3. State Management (Context API) ✅

```typescript
// Create context
const CartContext = createContext<CartContextType>(null!);

// Provider
export function CartProvider({ children }) {
  const [items, setItems] = useState<CartItem[]>([]);
  
  const addItem = (item: CartItem) => {
    setItems([...items, item]);
  };
  
  return (
    <CartContext.Provider value={{ items, addItem }}>
      {children}
    </CartContext.Provider>
  );
}

// Hook to use context
export function useCart() {
  return useContext(CartContext);
}

// Usage in component
function CheckoutButton() {
  const { items } = useCart();
  return <button>Checkout ({items.length} items)</button>;
}
```

---

**Reference:** Primary framework for LOVABLE_GEN_2.0 UI
