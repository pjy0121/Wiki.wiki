- RandomStageGenerator
```csharp
using System.Collections.Generic;
using UnityEngine;

public class RandomStageGenerator : MonoBehaviour
{
    [SerializeField] private GameObject[] platformPrefabs;
    [SerializeField] private int[] platformCounts;
    [SerializeField] private float minDistanceBetweenPlatforms;
    [SerializeField] private float yThreshold;

    private List<GameObject> spawnedPlatforms = new List<GameObject>();

    private void Start()
    {
        CreateStage();
    }

    private void CreateStage()
    {
        for (int i = 0; i < platformPrefabs.Length; i++)
        {
            for (int j = 0; j < platformCounts[i]; j++)
            {
                GameObject platform = Instantiate(platformPrefabs[i]);
                Vector3 position;

                do
                {
                    position = new Vector3(Random.Range(-5f, 5f), Random.Range(-5f, 5f), 0f);
                } while (IsPositionValid(position) == false);

                platform.transform.position = position;
                spawnedPlatforms.Add(platform);
            }
        }
    }

    private bool IsPositionValid(Vector3 position)
    {
        foreach (GameObject platform in spawnedPlatforms)
        {
            if (Vector3.Distance(platform.transform.position, position) < minDistanceBetweenPlatforms)
            {
                return false;
            }

            if (Mathf.Abs(platform.transform.position.y - position.y) < yThreshold)
            {
                return false;
            }
        }

        return true;
    }
}
```

- 랜덤 Seed를 도입한 RandomStageGenerator

```csharp
using System.Collections.Generic;
using UnityEngine;

public class RandomStageGenerator : MonoBehaviour
{
    [SerializeField] private GameObject[] platformPrefabs;
    [SerializeField] private int[] platformCounts;
    [SerializeField] private float minDistanceBetweenPlatforms;
    [SerializeField] private float yThreshold;
    [SerializeField] private int seed;

    private List<GameObject> spawnedPlatforms = new List<GameObject>();

    private void Start()
    {
        Random.InitState(seed);
        CreateStage();
    }

    private void CreateStage()
    {
        for (int i = 0; i < platformPrefabs.Length; i++)
        {
            for (int j = 0; j < platformCounts[i]; j++)
            {
                GameObject platform = Instantiate(platformPrefabs[i]);
                Vector3 position;

                do
                {
                    position = new Vector3(Random.Range(-5f, 5f), Random.Range(-5f, 5f), 0f);
                } while (IsPositionValid(position) == false);

                platform.transform.position = position;
                spawnedPlatforms.Add(platform);
            }
        }
    }

    private bool IsPositionValid(Vector3 position)
    {
        foreach (GameObject platform in spawnedPlatforms)
        {
            if (Vector3.Distance(platform.transform.position, position) < minDistanceBetweenPlatforms)
            {
                return false;
            }

            if (Mathf.Abs(platform.transform.position.y - position.y) < yThreshold)
            {
                return false;
            }
        }

        return true;
    }
}
```

- 플레이어 정보를 이용한 도달 가능 여부 체크 추가

```csharp
[SerializeField] private float playerJumpForce;
[SerializeField] private float playerSpeed;

private float maxJumpHeight;
private float maxJumpDistance;

private void Start()
{
    Random.InitState(seed);
    maxJumpHeight = (playerJumpForce * playerJumpForce) / (2 * Physics.gravity.magnitude);
    maxJumpDistance = (2 * playerJumpForce * playerSpeed) / Physics.gravity.magnitude;

    CreateStage();
}

private bool IsPositionValid(Vector3 position)
{
    ...
    if (Vector3.Distance(platform.transform.position, position) > maxJumpDistance)
    {
        return false;
    }

    if (Mathf.Abs(platform.transform.position.y - position.y) > maxJumpHeight)
    {
        return false;
    }
    ...
}
```

- 너비우선 탐색을 이용하여 모든 발판들의 도달 가능 여부를 확인하는 코드

```csharp
private void Start()
{
    Random.InitState(seed);
    maxJumpHeight = (playerJumpForce * playerJumpForce) / (2 * Physics.gravity.magnitude);
    maxJumpDistance = (2 * playerJumpForce * playerSpeed) / Physics.gravity.magnitude;

    CreateStage();

    if (IsStagePlayable() == false)
    {
        Debug.LogError("The generated stage is not playable. Please regenerate the stage.");
    }
}

private void CreateStage()
{
    ...
    platform.transform.position = position;
    platform.GetComponent<Platform>().SetIndex(spawnedPlatforms.Count); // 각 발판에 인덱스를 부여합니다.
    spawnedPlatforms.Add(platform);
    ...
}

private bool IsStagePlayable()
{
    bool[] visited = new bool[spawnedPlatforms.Count]; // 방문한 발판을 체크하는 배열입니다.

    Queue<int> queue = new Queue<int>();
    queue.Enqueue(0); // 0번째 발판부터 BFS를 시작합니다.
    visited[0] = true;

    while (queue.Count > 0)
    {
        int current = queue.Dequeue();

        for (int i = 0; i < spawnedPlatforms.Count; i++)
        {
            if (visited[i] == false && IsReachable(spawnedPlatforms[current].transform.position, spawnedPlatforms[i].transform.position))
            {
                queue.Enqueue(i);
                visited[i] = true;
            }
        }
    }

    // 모든 발판을 방문했다면 스테이지는 플레이 가능합니다.
    for (int i = 0; i < visited.Length; i++)
    {
        if (visited[i] == false)
        {
            return false;
        }
    }

    return true;
}

private bool IsReachable(Vector3 from, Vector3 to)
{
    // 발판 간의 거리와 높이 차이를 체크하여 도달 가능한지 확인합니다.
    return Vector3.Distance(from, to) <= maxJumpDistance && Mathf.Abs(from.y - to.y) <= maxJumpHeight;
}
```

- 사라지는 발판 만들기

```csharp
using UnityEngine;

public class BlinkingPlatform : MonoBehaviour
{
    [SerializeField] private float onTime = 1f;
    [SerializeField] private float offTime = 1f;

    private void Start()
    {
        StartCoroutine(Blink());
    }

    private IEnumerator Blink()
    {
        while(true)
        {
            yield return new WaitForSeconds(onTime);
            GetComponent<Renderer>().enabled = false; // 발판을 보이지 않게 합니다.
            GetComponent<Collider2D>().enabled = false; // 발판의 충돌체를 비활성화하여 플레이어가 통과할 수 있게 합니다.
            
            yield return new WaitForSeconds(offTime);
            GetComponent<Renderer>().enabled = true; // 발판을 다시 보이게 합니다.
            GetComponent<Collider2D>().enabled = true; // 발판의 충돌체를 활성화하여 플레이어가 서 있을 수 있게 합니다.
        }
    }
}
```