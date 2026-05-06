# base3333333333336import time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(text="Transfer(address,address,uint256)").hex()
SWAP_TOPIC = Web3.keccak(
    text="Swap(address,uint256,uint256,uint256,uint256,address)"
).hex()

WINDOW_BLOCKS = 20
ACTIVITY_THRESHOLD = 15


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Detecting active trader wallets...\n")

    last_block = w3.eth.block_number

    while True:
        try:
            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                from_block = current_block - WINDOW_BLOCKS
                to_block = current_block

                activity = defaultdict(int)

                logs = w3.eth.get_logs({
                    "fromBlock": from_block,
                    "toBlock": to_block,
                    "topics": [[TRANSFER_TOPIC, SWAP_TOPIC]]
                })

                for log in logs:

                    # Transfer event
                    if log["topics"][0].hex() == TRANSFER_TOPIC:
                        from_addr = decode_address(log["topics"][1])
                        to_addr = decode_address(log["topics"][2])
                        activity[from_addr] += 1
                        activity[to_addr] += 1

                    # Swap event
                    elif log["topics"][0].hex() == SWAP_TOPIC:
                        activity[log["address"]] += 1  # pool contract activity

                print(f"\nBlocks {from_block} → {to_block}")

                for wallet, count in activity.items():
                    if count >= ACTIVITY_THRESHOLD:
                        print("📊 Active Trader / Contract")
                        print("Address:", wallet)
                        print("Activity score:", count)
                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
