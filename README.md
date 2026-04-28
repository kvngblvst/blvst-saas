import { useEffect, useMemo, useState } from 'react'

// BLVST WARES — GLOBAL SAAS COMMERCE PLATFORM (SHOPIFY COMPETITOR ARCHITECTURE)
// Multi-tenant system: Stores + Users + Admin + Marketplace + Isolated databases
// No external dependencies (pure React + localStorage backend simulation)

/************************
 * MOCK SAAS DATABASE LAYER
 ************************/
const SaaSDB = {
  get(key, fallback) {
    try {
      const data = JSON.parse(localStorage.getItem(key))
      return data ?? fallback
    } catch {
      return fallback
    }
  },
  set(key, value) {
    localStorage.setItem(key, JSON.stringify(value))
  }
}

/************************
 * DEFAULT SEED
 ************************/
const SEED_STORES = [
  {
    id: 'blvst-main',
    name: 'BLVST WARES Official',
    owner: 'admin',
  }
]

const SEED_PRODUCTS = [
  { id: 1, storeId: 'blvst-main', name: 'Classic Tee', price: 15000, category: 'Tees' },
  { id: 2, storeId: 'blvst-main', name: 'Street Hoodie', price: 28000, category: 'Hoodies' },
]

/************************
 * SAAS CORE ENGINE
 ************************/
function getStoreProducts(allProducts, storeId) {
  return allProducts.filter(p => p.storeId === storeId)
}

/************************
 * MAIN APP (SHOPIFY KILLER SAAS)
 ************************/
export default function BlvstWares() {

  // GLOBAL STATE
  const [view, setView] = useState('marketplace') // marketplace | store | admin

  const [stores, setStores] = useState([])
  const [products, setProducts] = useState([])

  const [activeStore, setActiveStore] = useState(null)

  const [cart, setCart] = useState([])
  const [orders, setOrders] = useState([])

  const [user, setUser] = useState({ role: 'guest' })

  // AUTH MOCK
  const [login, setLogin] = useState({ email: '', password: '' })

  // STORE CREATION
  const [newStore, setNewStore] = useState('')

  // PRODUCT FORM
  const [form, setForm] = useState({ name: '', price: '', category: '' })

  /************************
   * INIT DATABASE
   ************************/
  useEffect(() => {
    const s = SaaSDB.get('stores', SEED_STORES)
    const p = SaaSDB.get('products', SEED_PRODUCTS)
    const o = SaaSDB.get('orders', [])

    setStores(s)
    setProducts(p)
    setOrders(o)

    setActiveStore(s[0])
  }, [])

  useEffect(() => SaaSDB.set('stores', stores), [stores])
  useEffect(() => SaaSDB.set('products', products), [products])
  useEffect(() => SaaSDB.set('orders', orders), [orders])

  /************************
   * AUTH (SIMPLIFIED SAAS LOGIN)
   ************************/
  function signIn() {
    if (login.email.includes('admin')) {
      setUser({ role: 'admin' })
    } else {
      setUser({ role: 'merchant' })
    }
    setView('store')
  }

  /************************
   * SAAS STORE MANAGEMENT
   ************************/
  function createStore() {
    if (!newStore) return

    const store = {
      id: Date.now().toString(),
      name: newStore,
      owner: login.email || 'user',
    }

    setStores([store, ...stores])
    setNewStore('')
  }

  /************************
   * CART ENGINE
   ************************/
  function addToCart(p) {
    setCart([...cart, p])
  }

  function removeFromCart(i) {
    const copy = [...cart]
    copy.splice(i, 1)
    setCart(copy)
  }

  const total = useMemo(() => cart.reduce((s, i) => s + i.price, 0), [cart])

  /************************
   * CHECKOUT ENGINE
   ************************/
  function checkout() {
    const order = {
      id: Date.now(),
      storeId: activeStore?.id,
      items: cart,
      total,
      status: 'pending',
      createdAt: new Date().toISOString(),
    }

    setOrders([order, ...orders])
    setCart([])

    SaaSDB.set('orders', [order, ...orders])

    window.open(
      `https://wa.me/?text=${encodeURIComponent(`NEW ORDER\nSTORE:${activeStore.name}\nTOTAL: ₦${total}`)}`,
      '_blank'
    )
  }

  /************************
   * PRODUCT MANAGEMENT (MULTI-TENANT)
   ************************/
  function addProduct() {
    if (!form.name || !form.price || !activeStore) return

    const product = {
      id: Date.now(),
      storeId: activeStore.id,
      name: form.name,
      price: Number(form.price),
      category: form.category || 'General',
    }

    setProducts([product, ...products])
    setForm({ name: '', price: '', category: '' })
  }

  const storeProducts = useMemo(() => {
    if (!activeStore) return []
    return getStoreProducts(products, activeStore.id)
  }, [products, activeStore])

  /************************
   * MARKETPLACE VIEW
   ************************/
  if (view === 'marketplace') {
    return (
      <div className='min-h-screen bg-black text-white p-6'>
        <h1 className='text-3xl font-black'>BLVST GLOBAL SAAS MARKETPLACE</h1>

        <div className='mt-6 grid md:grid-cols-3 gap-4'>
          {stores.map(s => (
            <div key={s.id} className='bg-white text-black p-4 rounded'>
              <h2 className='font-bold'>{s.name}</h2>
              <button
                onClick={() => {
                  setActiveStore(s)
                  setView('store')
                }}
                className='bg-black text-white px-3 py-1 mt-2'
              >
                Enter Store
              </button>
            </div>
          ))}
        </div>

        <div className='mt-6'>
          <input
            className='text-black p-2'
            placeholder='Create store name'
            value={newStore}
            onChange={e => setNewStore(e.target.value)}
          />
          <button onClick={createStore} className='bg-green-600 px-3 py-2 ml-2'>
            Create Store
          </button>
        </div>
      </div>
    )
  }

  /************************
   * STORE FRONT (LIKE SHOPIFY STORE)
   ************************/
  return (
    <div className='min-h-screen bg-black text-white'>

      {/* NAV */}
      <header className='p-4 border-b border-white/10 flex justify-between'>
        <div>
          <h1 className='font-black'>{activeStore?.name}</h1>
          <button onClick={() => setView('marketplace')} className='text-xs text-gray-400'>Switch Store</button>
        </div>
        <div>🛒 {cart.length}</div>
      </header>

      {/* STORE CONTROLS */}
      {user.role === 'admin' && (
        <div className='p-4 border m-4'>
          <input className='text-black p-2' placeholder='name' value={form.name} onChange={e => setForm({ ...form, name: e.target.value })} />
          <input className='text-black p-2' placeholder='price' value={form.price} onChange={e => setForm({ ...form, price: e.target.value })} />
          <button onClick={addProduct} className='bg-blue-600 px-3 ml-2'>Add Product</button>
        </div>
      )}

      {/* PRODUCTS */}
      <div className='p-4 grid md:grid-cols-4 gap-4'>
        {storeProducts.map(p => (
          <div key={p.id} className='bg-white text-black p-3'>
            <h3>{p.name}</h3>
            <p>₦{p.price}</p>
            <button onClick={() => addToCart(p)} className='bg-black text-white w-full'>Add</button>
          </div>
        ))}
      </div>

      {/* CART */}
      <div className='p-4 border-t'>
        {cart.map((c, i) => (
          <div key={i} className='flex justify-between'>
            <span>{c.name}</span>
            <button onClick={() => removeFromCart(i)}>x</button>
          </div>
        ))}

        {cart.length > 0 && (
          <button onClick={checkout} className='bg-green-600 px-4 py-2 mt-2'>Checkout</button>
        )}
      </div>
    </div>
  )
}
