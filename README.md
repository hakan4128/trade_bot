# trade_botimport yfinance as yf
import requests
from telegram import Bot
import time

# Telegram setup
bot = Bot(token="8565075766:AAF2ueJAwEvcheD_zn_cQ3Uc8ohYlDq2Tjo")
chat_id = 1215648496

# Hisse listesi
tickers = ["VERO", "RILY"]

while True:
    for ticker in tickers:
        data = yf.Ticker(ticker)
        hist = data.history(period="5d", interval="5m")  # 5 dk grafik
        current_price = hist['Close'][-1]
        vwap = (hist['Close'] * hist['Volume']).cumsum() / hist['Volume'].cumsum()
        
        # Fake spike kontrolü
        first_spike = (hist['Close'].pct_change() > 0.15).any()
        risk = "Yüksek" if first_spike else "Orta"
        
        # Basit giriş/stop/hedef
        entry = current_price if not first_spike else None
        stop = vwap[-1]*0.98 if entry else None
        target = current_price*1.2 if entry else None
        
        # Haber kontrol (News API)
        news_url = f"https://newsapi.org/v2/everything?q={ticker}&apiKey=faa07be90ca14be99127cefc5d386818"
        news = requests.get(news_url).json()
        headlines = [article['title'] for article in news['articles'][:3]]
        
        # Telegram bildirim
        message = f"{ticker}\nEntry: {entry}\nStop: {stop}\nTarget: {target}\nRisk: {risk}\nNews: {headlines}"
        bot.send_message(chat_id=chat_id, text=message)
        
    time.sleep(300)  # 5 dk bekle
