# Python practice

Three independent scripts explore dictionaries, loops, random choices and graphics. Start with Python 3 in a terminal.

```sh
git clone https://github.com/afreenpoly/Python.git
cd Python
python3 passwordgenerator.py
```

Enter counts for letters, symbols and digits. The script shuffles the combined characters and prints one string. It uses `random` for practice. Use a password manager for actual credentials.

## Draw a dot painting

Run `python3 million-dollar-baby.py` on a desktop with Tk support. The Turtle window draws 100 dots in ten rows using a fixed RGB palette. Click the window to close it.

## Run the auction

[blind_auction.py](blind_auction.py) expects a missing local `art.py` module. Its only use is the opening banner. Create `art.py` beside the script with this line

```python
logo = "Blind auction"
```

Run `python3 blind_auction.py`. Enter a name and an integer bid, then choose `1` for another bidder or `2` to see the highest bid. Reusing a name replaces its previous bid.
