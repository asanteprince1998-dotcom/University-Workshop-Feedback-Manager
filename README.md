# Unit 7 Assignment: University Workshop Feedback Manager
# QUESTION 1: STRING MANIPULATION
raw_feedback = " THE SPEAKER WAS GREAT but THE ROOM WAS COLD "
 
cleaned_feedback = raw_feedback.strip()
cleaned_feedback = cleaned_feedback.lower()
cleaned_feedback = cleaned_feedback.replace("speaker", "presenter")
cleaned_feedback = " ".join(cleaned_feedback.split())
final_feedback = cleaned_feedback.title()
 
print(f"Cleaned feedback: {final_feedback}")
 
 
# QUESTION 2: WRITING, READING, AND APPENDING TO A FILE
feedback_list = [
    final_feedback,
    "The presenter was knowledgeable and the examples were helpful.",
    "The workshop was well organized and the activities were interesting."
]
 
# Write the three feedback messages to feedback.txt.
# The w mode creates the file or replaces its previous contents.
with open("feedback.txt", "w", encoding="utf-8") as feedback_file:
    for message in feedback_list:
        feedback_file.write(message + "\n")
 
print("\nFeedback after initial writing:")
with open("feedback.txt", "r", encoding="utf-8") as feedback_file:
    for line in feedback_file:
        print(line.strip())
 
# Append one additional message without deleting existing feedback.
additional_feedback = (
    "The presenter explained the topic clearly and the session was great."
)
with open("feedback.txt", "a", encoding="utf-8") as feedback_file:
    feedback_file.write(additional_feedback + "\n")
 
print("\nFeedback after appending a new message:")
with open("feedback.txt", "r", encoding="utf-8") as feedback_file:
    for line in feedback_file:
        print(line.strip())
 
 
# QUESTION 3: EXCEPTION HANDLING
print("\nChecking feedback.txt with exception handling:")
try:
    with open("feedback.txt", "r", encoding="utf-8") as feedback_file:
        for line in feedback_file:
            print(line.strip())
except FileNotFoundError:
    print("File not found. Please create feedback.txt first.")
except PermissionError:
    print("Permission denied. Close the file and try again.")
finally:
    print("Operation completed.")
 
 
# QUESTION 4: ANALYSING FEEDBACK AND CREATING A SUMMARY
with open("feedback.txt", "r", encoding="utf-8") as feedback_file:
    all_feedback = feedback_file.readlines()
 
total_feedback = len(all_feedback)
 
# Count feedback entries containing the whole word "great".
# lower() makes the check case-insensitive; split() avoids partial matches.
great_mentions = sum(
    1
    for line in all_feedback
    if "great" in line.lower().replace(".", "").replace(",", "").split()
)
 
summary_text = (
    "=== Workshop Feedback Summary ===\n"
    f"Total Feedback: {total_feedback}\n"
    f"Mentions of 'Great': {great_mentions}\n"
)
 
with open("summary.txt", "w", encoding="utf-8") as summary_file:
    summary_file.write(summary_text)
 
print("\n" + summary_text)
