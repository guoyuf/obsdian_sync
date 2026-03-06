The **Parabolic SAR** (Stop and Reverse) is a popular technical indicator used by traders to determine trend direction and potential reversal points. Developed by J. Welles Wilder Jr., its "trailing" nature makes it a favorite for setting stop-loss orders.

Here is the breakdown of the formula and how it functions.

---

## The Formula

The calculation for the next period’s SAR depends on whether the market is currently in an **Uptrend** or a **Downtrend**.

### 1. For an Uptrend

$$SAR_{n+1} = SAR_n + \alpha(EP - SAR_n)$$

### 2. For a Downtrend

$$SAR_{n+1} = SAR_n - \alpha(SAR_n - EP)$$

---

## Variable Definitions

To make sense of the math, you need to understand the three core components:

- **$SAR_n$:** The current period's SAR value.
    
- **$EP$ (Extreme Point):** * In an **uptrend**, this is the highest high reached during the current trend.
    
    - In a **downtrend**, this is the lowest low reached during the current trend.
        
- **$\alpha$ (Acceleration Factor):** This is the "speed" of the indicator.
    
    - It typically starts at **0.02**.
        
    - Every time the price hits a new $EP$ (a new high in an uptrend or a new low in a downtrend), $\alpha$ increases by 0.02.
        
    - It continues to increase until it hits a **maximum value** (usually **0.20**), regardless of how much longer the trend lasts.
        

---

## How It Works in Plain English

The SAR is designed to "chase" the price.

1. **The Gap:** It starts with a gap between the price and the SAR dot.
    
2. **The Acceleration:** As the trend continues and reaches new highs/lows, the Acceleration Factor ($\alpha$) increases, causing the SAR dots to move faster toward the price.
    
3. **The Flip:** When the price eventually touches or crosses the SAR dot, the trend is considered "broken." The indicator then flips to the opposite side of the price, resets the Acceleration Factor to 0.02, and begins the process again.
    

> **Pro Tip:** Because the SAR is always "in" the market (it’s either long or short), it can produce "whipsaws" (false signals) in sideways or choppy markets. It performs best in clear, trending environments.

---

**Would you like me to help you interpret a specific chart or explain how to combine the SAR with other indicators like the RSI?**