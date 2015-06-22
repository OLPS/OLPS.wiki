* Target Task

In this section, we first motivate the portfolio selection problem~\citep{GOW12,LH14} via a real-life example and then formulate the on-line portfolio selection model, which will be used in our model.

Before formally formulating the problem, let us consider a representative real life problem faced by everybody.
John is a 30 year old young man, who has a capital of \$10, 000. He wants to increase the capital to \$1, 000, 000 by the time he retires at the age of 60, in order to maintain his current living standards.
He has no other sources of income, and only relies on this initial capital.
He aims to achieve this target by investing in financial markets, which consists of three assets, that is, Microsoft (stock, symbol: ``MSFT"), Goldman Sachs (stock, symbol: ``GS"), and Treasury bill.
All historical records on the three assets, mainly price quotes, are publicly available.
Then, every month\footnote{Here, ``month" represents a period, which can be one day, one week, or one month, etc.}, John gets new information about the assets and faces one crucial problem, that is, ``How to allocate (rebalance) his capital every month such that his allocation can increase his money in the long run?"

% Preliminary Market definition (Price, Return)
Now let us formally formulate the above task.  Suppose we have a finite number of $m\geq 2$ investment assets, over which a investor can invest for a finite number of $n\geq 1$ periods.

On the $t^{\mathrm{th}}$ period, $t=1, \dots, n$, the asset (close) prices are represented by a vector  $\mathbf{p}_{t}\in\mathbb{R}_{+}^{m}$, and each element $p_{t, i}, i = 1, \dots, m$ represents the close price of asset $i$.
Their price changes are represented by a \textit{price relative vector} $\mathbf{x}_{t}\in {\mathbb{R}}_{+}^{m}$,  each component of which denotes the ratio of $t^{th}$ close price to last close price, that is, ${x}_{t, i}=\frac{p_{t, i}}{p_{t-1, i}}$.
Thus, an investment in asset $i$ throughout period $t$ changes by a factor of $x_{t, i}$.
Let us denote by ${\mathbf{x}}_{1}^{n}=\left\{ {\mathbf{x}}_{1}, \ldots, {\mathbf{x}}_{n}  \right\}$ a sequence of price relative vectors for $n$ periods, and ${\mathbf{x}}_{s}^{e}=\left\{ {\mathbf{x}}_{s}, \ldots, {\mathbf{x}}_{e}  \right\}, 1\leq s<e\leq n$ as a market window.

% Investment/Portfolio definitions
An investment in the  market for the $t^{th}$ period is specified by \textit{portfolio vector} ${\mathbf{b}}_{t}=\left(b_{t, 1}, \ldots, b_{t, m}\right)$, where $b_{t, i}, i=1, \dots, m$ represents the proportion of wealth invested in asset ${i}$ at the beginning of $t^{th}$ period.
Typically, portfolio is self-financed and no margin/short sale is allowed, therefore each entry of a portfolio is non-negative and adds up to one, that is, ${\mathbf{b}}_{t}\in \Delta_{m}$, where ${\Delta}_{m}=\left\{{\mathbf{b}}_{t} : {\mathbf{b}}_{t}\succeq 0, \sum_{i=1}^{m} b_{t, i} = 1\right\}$\footnote{$\succeq 0$ denotes that each element of the vector is non-negative.}.
The investment procedure is represented by a \textit{portfolio strategy}, that is,  $\mathbf{b}_{1}=\left(\frac{1}{m}, \dots, \frac{1}{m}\right)$ and the following sequence of mappings,
\begin{equation}\nonumber
{\mathbf{b}}_{t}: {\mathbb{R}}_{+}^{m\left(t-1\right)}\rightarrow \Delta_{m}, t=2, 3, \ldots,
\end{equation}
where ${\mathbf{b}}_{t}={\mathbf{b}}_{t}\left(\mathbf{x}_{1}^{t-1}\right)$ is the portfolio determined at the beginning of $t^{th}$ period upon observing past market behaviors.
We denote by ${\mathbf{b}}_{1}^{n}=\left\{\mathbf{b}_{1}, \dots, \mathbf{b}_{n}\right\}$ the strategy for $n$ periods, which is the output of an on-line portfolio selection strategy.

% Investment Feedback
On the ${t}^{\mathrm{th}}$ period, a portfolio ${\mathbf{b}}_{t}$ produces a \textit{portfolio period return} ${s}_{t}$, that is, the wealth changes by a factor of ${s}_{t}={\mathbf{b}}_{t}^{\top}{\mathbf{x}}_{t}=\sum_{i=1}^{m} b_{t, i}x_{t, i}$.
Since we reinvest and adopt relative prices, the wealth would change multiplicatively.
Thus, after $n$  periods, a portfolio strategy ${\mathbf{b}}_{1}^{n}$ will produce a \textit{portfolio cumulative wealth} of ${S}_{n}$, which changes initial wealth by a factor of $\prod_{t=1}^{n} {\mathbf{b}}_{t}^{\top} {\mathbf{x}}_{t}$,
\begin{equation}\nonumber
{S}_{n}\left({\mathbf{b}}_{1}^{n}, {\mathbf{x}}_{1}^{n}\right) =  {S}_{0} \prod_{t=1}^{n} {\mathbf{b}}_{t}^{\top}  {\mathbf{x}}_{t},
\end{equation}
where ${S}_{0}$ denotes initial wealth, and is set to
$\$1$  for convenience.