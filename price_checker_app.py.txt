import streamlit as st
import pandas as pd
import requests
from bs4 import BeautifulSoup
import re
from io import BytesIO

# --- Helper functions ---
def scrape_google_shopping(query, max_results=3):
    """Scrape Google Shopping for a query and return top N competitors with prices."""
    url = f"https://www.google.com/search?tbm=shop&q={query}"
    headers = {"User-Agent": "Mozilla/5.0"}
    r = requests.get(url, headers=headers, timeout=10)
    soup = BeautifulSoup(r.text, "html.parser")

    results = []
    items = soup.select("div.sh-dgr__content")  # Google Shopping item container
    for item in items[:max_results]:
        title = item.select_one("h4").get_text(" ", strip=True) if item.select_one("h4") else "N/A"
        link_tag = item.select_one("a")
        link = "https://www.google.com" + link_tag["href"] if link_tag else "N/A"
        price_tag = item.select_one(".a8Pemb")
        price_text = price_tag.get_text(strip=True) if price_tag else ""
        price_val = None
        if price_text:
            cleaned = re.sub(r"[^\d.]", "", price_text.replace(",", ""))
            try:
                price_val = float(cleaned)
            except:
                pass
        if price_val:
            results.append({"title": title, "link": link, "price": price_val})
    return results


def compare_prices(our_price, competitors):
    """Add % difference column comparing to our price."""
    out = []
    for comp in competitors:
        diff = round(((comp["price"] - our_price) / our_price) * 100, 2) if our_price else None
        comp["pct_diff"] = diff
        out.append(comp)
    return out


def process_file(df):
    """Process uploaded CSV, scrape competitors, return enriched DataFrame."""
    output_rows = []
    for _, row in df.iterrows():
        name = str(row.get("name") or row.get("product_name") or row.get("Product Name"))
        our_price = float(row.get("price") or row.get("Price") or 0)
        competitors = scrape_google_shopping(name, max_results=3)
        compared = compare_prices(our_price, competitors)
        for i, comp in enumerate(compared, start=1):
            output_rows.append({
                "name": name,
                "our_price": our_price,
                f"competitor_{i}_title": comp["title"],
                f"competitor_{i}_price": comp["price"],
                f"competitor_{i}_pct_diff": comp["pct_diff"],
                f"competitor_{i}_link": comp["link"],
            })
    return pd.DataFrame(output_rows)


# --- Streamlit Dashboard ---
st.set_page_config(page_title="Competitor Price Checker", layout="wide")

st.title("🛒 Competitor Price Checker (Google Shopping)")
st.write("Upload your product file and compare with top 3 competitors on Google Shopping.")

uploaded_file = st.file_uploader("Upload CSV file", type=["csv"])

if uploaded_file:
    df = pd.read_csv(uploaded_file)
    st.subheader("Your Products")
    st.dataframe(df)

    if st.button("Check Competitors"):
        with st.spinner("Scraping Google Shopping... this may take a while ⏳"):
            results = process_file(df)

        st.success("Done! ✅")
        st.subheader("Competitor Price Comparison")
        st.dataframe(results)

        # Download enriched CSV
        csv_buffer = BytesIO()
        results.to_csv(csv_buffer, index=False)
        st.download_button(
            label="📥 Download Updated CSV",
            data=csv_buffer.getvalue(),
            file_name="competitor_prices.csv",
            mime="text/csv"
        )

st.markdown("---")
st.caption("⚠️ Note: This demo scrapes Google Shopping directly. Google may block requests or show captchas if used heavily.")
