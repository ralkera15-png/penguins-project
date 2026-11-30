import csv

# Function 1: Read the CSV file
def read_data(filename):
    with open(filename, "r") as file:
        reader = csv.DictReader(file)
        data = list(reader)
    return data


# Function 2: Group penguins by species
def group_by_species(data):
    groups = {}

    for row in data:
        species = row["species"]

        if species not in groups:
            groups[species] = []

        groups[species].append(row)

    return groups


# Function 3: Calculate average body mass
def calculate_average(groups):
    averages = {}

    for species in groups:
        total = 0
        count = 0

        for penguin in groups[species]:
            if penguin["body_mass_g"] != "NA":
                total += float(penguin["body_mass_g"])
                count += 1

        if count > 0:
            averages[species] = total / count

    return averages


# Function 4: Find the highest average
def find_highest_average(averages):
    highest_species = max(averages, key=averages.get)
    highest_average = averages[highest_species]

    return highest_species, highest_average


# Function 5: Write results to a CSV file
def write_results(averages, highest, filename):
    with open(filename, "w", newline="") as file:
        writer = csv.writer(file)

        writer.writerow([
            "Species",
            "Average Body Mass (g)",
            "Highest Average Species"
        ])

        for species in averages:
            writer.writerow([
                species,
                round(averages[species], 2),
                highest[0]
            ])


# Main Program
data = read_data("/penguins.csv")

groups = group_by_species(data)

averages = calculate_average(groups)

highest = find_highest_average(averages)

write_results(averages, highest, "penguin_results.csv")

print("Average Body Mass by Species:")

for species in averages:
    print(species, ":", round(averages[species], 2), "grams")

print("\nSpecies with the highest average body mass:")
print(highest[0], "-", round(highest[1], 2), "grams")

print("\nResults saved to penguin_results.csv")
