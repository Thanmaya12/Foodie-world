# Foodie-world
import { createFileRoute, Link } from "@tanstack/react-router";
import hero from "../assets/hero.jpg";
import { FoodCard } from "../components/FoodCard";
import { menuItems } from "../data/menu";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Foodie World — Order Delicious Food Online" },
      { name: "description", content: "Order pizza, burgers, biryani and ice cream online from Foodie World." },
      { property: "og:title", content: "Foodie World — Order Delicious Food Online" },
      { property: "og:description", content: "Order pizza, burgers, biryani and ice cream online." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Home,
});

const features = [
  { icon: "🚀", title: "Fast Delivery", text: "Hot food at your door in 30 minutes." },
  { icon: "🥗", title: "Fresh Ingredients", text: "Cooked fresh every day, never frozen." },
  { icon: "💸", title: "Best Prices", text: "Tasty meals that fit every budget." },
];

function Home() {
  return (
    <>
      <section className="hero">
        <div className="hero__text">
          <span className="hero__pill">🔥 Hot & fresh, every time</span>
          <h1 className="hero__title">
            Delicious food, <span className="text-gradient">delivered fast</span>
          </h1>
          <p className="hero__subtitle">
            From cheesy pizzas to royal biryani — order your favourites from Foodie World in just a few taps.
          </p>
          <div className="hero__buttons">
            <Link to="/menu" className="btn btn--primary btn--large">Order Now</Link>
            <Link to="/about" className="btn btn--outline btn--large">Learn More</Link>
          </div>
        </div>
        <div className="hero__image-wrap">
          <img src={hero} alt="A table full of pizza, burgers, biryani and ice cream" className="hero__image" fetchPriority="high" />
        </div>
      </section>

      <section className="section">
        <div className="features">
          {features.map((f) => (
            <div key={f.title} className="feature">
              <span className="feature__icon">{f.icon}</span>
              <h3>{f.title}</h3>
              <p>{f.text}</p>
            </div>
          ))}
        </div>
      </section>

      <section className="section">
        <h2 className="section__title">Popular Dishes</h2>
        <p className="section__subtitle">Our customers' all-time favourites</p>
        <div className="food-grid">
          {menuItems.map((item) => (
            <FoodCard key={item.id} item={item} />
          ))}
        </div>
      </section>
    </>
  );
}
