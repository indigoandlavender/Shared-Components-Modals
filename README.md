# Riad Shared Components

Stable, tested components shared across Riad di Siena properties. **Do not modify unless intentionally updating.**

## BookingModal

One modal component that handles all booking types:
- **Rooms** (Riad + Douaria) - iCal availability, check-in/check-out dates, guests, city tax
- **Kasbah** - Arrival date, nights selector, rooms selector
- **Desert Camp** - Arrival date, nights selector, tents selector

### Installation

Copy `components/BookingModal.tsx` to your project's components folder.

### Usage

```tsx
import BookingModal from "@/components/BookingModal";
import { useCurrency } from "@/components/CurrencyContext";

const PAYPAL_CLIENT_ID = "your-paypal-client-id";

// Inside your component:
const { formatPrice } = useCurrency();
const [isModalOpen, setIsModalOpen] = useState(false);
```

### Example: Room Booking (Riad/Douaria)

```tsx
<BookingModal
  isOpen={isModalOpen}
  onClose={() => setIsModalOpen(false)}
  item={{
    id: room.Room_ID,
    name: room.Name,
    priceEUR: room.Price_EUR,
    iCalURL: room.iCal_URL,  // Optional - enables availability checking
  }}
  config={{
    maxGuests: 2,            // Show guests selector (1-2)
    hasCityTax: true,        // Add €2.50/guest/night
    selectCheckout: true,    // Calendar picks check-in then check-out
  }}
  formatPrice={formatPrice}
  paypalClientId={PAYPAL_CLIENT_ID}
/>
```

### Example: Kasbah Booking

```tsx
<BookingModal
  isOpen={isModalOpen}
  onClose={() => setIsModalOpen(false)}
  item={{
    id: experience.Package_ID,
    name: experience.Name,
    priceEUR: experience.Price_EUR,
  }}
  config={{
    maxNights: 5,            // Nights selector: 1-5
    maxUnits: 3,             // Rooms selector: 1-3
    unitLabel: "room",       // Label for units
    selectCheckout: false,   // Calendar picks arrival, then select nights
    propertyName: "The Kasbah",
  }}
  formatPrice={formatPrice}
  paypalClientId={PAYPAL_CLIENT_ID}
/>
```

### Example: Desert Camp Booking

```tsx
<BookingModal
  isOpen={isModalOpen}
  onClose={() => setIsModalOpen(false)}
  item={{
    id: tent.Tent_ID,
    name: tent.Name,
    priceEUR: tent.Price_EUR,
  }}
  config={{
    maxNights: 3,            // Nights selector: 1-3
    maxUnits: 4,             // Tents selector: 1-4
    unitLabel: "tent",       // Label for units
    selectCheckout: false,   // Calendar picks arrival, then select nights
    propertyName: "The Desert Camp",
  }}
  formatPrice={formatPrice}
  paypalClientId={PAYPAL_CLIENT_ID}
/>
```

### Props Reference

#### `item` (required)
| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Unique ID (Room_ID, Package_ID, Tent_ID) |
| `name` | string | Display name |
| `priceEUR` | string | Price per night (or per unit per night) |
| `iCalURL` | string? | Optional iCal URL for availability checking |

#### `config` (required)
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `maxGuests` | number | 0 | Max guests (0 = no selector) |
| `maxNights` | number | 5 | Max nights for selector (when selectCheckout=false) |
| `maxUnits` | number | 0 | Max rooms/tents (0 = no selector) |
| `unitLabel` | string | "room" | Label for units ("room" or "tent") |
| `hasCityTax` | boolean | false | Add city tax to total |
| `cityTaxPerNight` | number | 2.5 | City tax per guest per night |
| `selectCheckout` | boolean | true | true=pick checkout date, false=pick nights |
| `propertyName` | string? | - | Property name for booking record |
| `paypalContainerId` | string | "paypal-booking-container" | Unique container ID |

#### Other Props
| Property | Type | Description |
|----------|------|-------------|
| `isOpen` | boolean | Modal visibility |
| `onClose` | () => void | Close handler |
| `formatPrice` | (amount: number) => string | Price formatter from CurrencyContext |
| `paypalClientId` | string | PayPal client ID |
| `onBookingComplete` | (booking: BookingData) => void | Optional callback after successful booking |

### Behavior by Mode

#### Room Mode (`selectCheckout: true`)
1. Calendar shows check-in/check-out selection
2. Booked dates shown with shaded background
3. Can checkout on first day of next booking (checkout is morning)
4. Guests selector with +/- buttons
5. City tax calculated and shown

#### Experience Mode (`selectCheckout: false`)
1. Calendar shows single arrival date selection
2. Nights selector appears after date selected
3. Units (rooms/tents) selector if maxUnits > 0
4. Price = pricePerUnit × units × nights

### Styling

The modal uses these Tailwind classes that should be defined in your project:
- `bg-[#f8f5f0]` - Warm sand background
- `text-foreground` - Your foreground color
- `font-serif` - Your serif font

### Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | Dec 25, 2025 | Initial release - unified modal for all property types |
