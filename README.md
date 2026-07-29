import time

def construct_building():
    stages = [
        "🏗️ Planning the Building...",
        "🚜 Preparing the Construction Site...",
        "🧱 Laying the Foundation...",
        "🏢 Constructing the Walls...",
        "🏠 Building the Roof...",
        "🚪 Installing Doors and Windows...",
        "⚡ Installing Electrical and Plumbing Systems...",
        "🎨 Painting and Finishing...",
        "✅ Building Construction Completed!"
    ]

    print("=== BUILDING CONSTRUCTION SIMULATION ===\n")

    for stage in stages:
        print(stage)
        time.sleep(2)

if __name__ == "__main__":
    construct_building()
