# ProgrammingAssignment01


public int BSTAssignment() {
    // complexityFactor = 1, afterHoursPenalty = 0
    return estimateResolutionHours(1, 0);
}

public int estimateResolutionHours(int complexityFactor) {
    if (complexityFactor < 1)
        throw new IllegalArgumentException("complexityFactor must be >= 1");
    return estimateResolutionHours(complexityFactor, 0);
}

public int estimateResolutionHours(int complexityFactor, int afterHoursPenalty) {
    if (complexityFactor < 1)
        throw new IllegalArgumentException("complexityFactor must be >= 1");
    if (afterHoursPenalty < 0)
        throw new IllegalArgumentException("afterHoursPenalty must be >= 0");

    int base = (6 - priority) * 2 + daysOpen;
    int estimate = base * complexityFactor + afterHoursPenalty;

    return Math.max(1, estimate);
}





@Override
public int urgencyScore() {
    int score = 0;

    score += getPriority() * 10;
    score += getDaysOpen() * 2;
    score += labCritical ? 20 : 0;
    score += Math.min(affectedUsers, 30);
    score += "Printer".equalsIgnoreCase(deviceType) ? 5 : 0;

    return score;
}










@Override
public int urgencyScore() {
    int score = getPriority() * 10 + getDaysOpen();

    if (securityIssue) {
        score += 25;
    }

    if (affectsLogin) {
        score += 15;
    }

    if ("VPN".equalsIgnoreCase(system)) {
        score += 8;
    }

    return score;
}








public Ticket findByIdBinarySearch(int id) {
    int left = 0;
    int right = size - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;
        int midId = tickets[mid].getId();

        if (midId == id) {
            return tickets[mid];
        } else if (midId < id) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return null; // not found
}
